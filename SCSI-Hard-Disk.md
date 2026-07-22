# SCSI Hard Disk

OpenMac's newest and most involved subsystem is a from-scratch NCR 5380 SCSI controller, a hand-built Apple Partition Map disk layout, and a hand-assembled 68k disk driver that together let the Classic ROM's own, completely unmodified boot code discover a hard disk, validate and load its driver, run that driver, and mount its HFS volume — over an emulated SCSI bus, the same way it would on real hardware. **The volume mounts on the first attempt**, and runtime reads genuinely traverse the emulated bus end-to-end. This page documents the controller, the disk layout, the ROM's driver-load path, and the driver itself in enough detail to stand as the permanent technical record of how it works.

## Why This Is Hard

Getting a hard disk to "work" is easy if the emulator just intercepts a few driver entry points and reads a raw image, the same way OpenMac's floppy support does (see [[Boot Process]]). Real SCSI hard disk support is a much deeper stack, and every layer had to be independently correct before any of it worked end to end:

1. A controller chip that implements the actual SCSI bus protocol — phases, handshaking, arbitration — not just "return the requested bytes."
2. A disk image laid out exactly the way Apple's partition map format expects, because the ROM parses that layout itself.
3. A driver — actual 68k machine code, matched to this specific disk — that the ROM loads *from the disk* and runs, because real Macintosh hard disks each carry their own driver rather than relying on one built into the ROM.
4. Correct participation in the classic Mac OS Device Manager's completion contract, because the ROM's own File Manager is the thing waiting on the result.

## The NCR 5380 Controller

The controller lives in a 512 KB address block; the Classic ROM addresses it at base `$5FF000` (aliased across `$580000`–`$5FFFFF`). The register number is decoded as `(addr >> 4) & 7`, with each register readable and writable as its own byte address — and, as with the real chip, several of the eight register numbers mean something different on a read than on a write:

| Reg | Read | Write |
|---|---|---|
| 0 | Current SCSI Data (CSD) | Output Data Register (ODR) |
| 1 | Initiator Command Register (ICR) | Initiator Command Register (ICR) |
| 2 | Mode Register (MR) | Mode Register (MR) |
| 3 | Target Command Register (TCR) | Target Command Register (TCR) |
| 4 | Current SCSI Bus Status (CSR) | Select Enable Register (SER) |
| 5 | Bus and Status Register (BSR) | Start DMA Send |
| 6 | Input Data Register (IDR) | Start DMA Target Receive |
| 7 | Reset Parity/Interrupt Request (clears on read) | Start DMA Initiator Receive |

The ROM drives this controller entirely by polling status bits — no SCSI interrupt is needed for boot-time use, which kept the first working version of the model simple. (Wiring an actual SCSI IRQ through the VIA is tracked as future hardening, not required for the ROM's own boot-time use of the bus.)

### Bus Phases

```
Bus Free → Arbitration → Selection → Command → Data In/Out → Status → Message In → Bus Free
```

| Phase | Entered when | What happens |
|---|---|---|
| Bus Free | reset, or Message In completes | idle |
| Arbitration | Mode Register's Arbitrate bit (bit 0) is set while the bus is free | the initiator writes its own ID (`0x80`) to the Output Data Register; Arbitration-In-Progress (ICR bit 6) reads back set once arbitration is won |
| Selection | `/SEL` is asserted (ICR bit 2) with `/BSY` released (bit 3 clear) | the target ID appears on the Output Data Register *after* the `/SEL` edge — so the model tests the full condition (`/SEL` asserted, `/BSY` released, target's ID bit present) on every write, not just at the edge |
| Command | the target recognizes its own ID on the bus | the initiator clocks Command Descriptor Block bytes into the Output Data Register, one per handshake |
| Data In / Data Out | the command has been fully clocked in and decoded | data bytes flow via the Data register, direction set by the command |
| Status | the data phase (if any) completes | the target presents one status byte (`0x00` GOOD, `0x02` CHECK CONDITION) |
| Message In | the status byte has been read | the target presents a Command Complete message (`0x00`), then the bus returns to Bus Free |

### The Key Correctness Fix

The single most important fix in the entire SCSI bring-up was in the per-byte handshake, not in any higher-level logic. Real SCSI handshaking works like this: the target asserts `/REQ` to say "ready for the next byte"; the initiator clocks the byte and asserts `/ACK`; **the target must drop `/REQ` while `/ACK` is held**, and only re-assert it once `/ACK` is released, before the next byte can move.

An early version of the model left `/REQ` asserted throughout. The ROM's own per-byte send loop — assert `/ACK`, wait for `/REQ` to fall, release `/ACK` — never saw `/REQ` fall, so it spun. While it spun, interrupts continued to fire, and their handlers corrupted the in-flight Command Descriptor Block sitting in low memory before the ROM ever got to send it. The observable symptom was the target latching a garbage command:

```
08 EE EE EE EE EE
```

The natural read of that was "the ROM is sending garbage." It wasn't. The ROM had built a perfectly valid block-0 `READ(6)` command at low-memory `$09FA`:

```
08 00 00 00 01 00
```
(opcode `0x08` = `READ(6)`; three LBA bytes = block 0; block count = 1; control byte = 0.)

— it just never got sent intact, because the bus model never let its own send loop finish. The fix was one conditional in the handshake:

```cpp
bool reqAsserted() const {
    // /REQ must be down while /ACK is held.
    if (icr_ & 0x10) return false;
    switch (phase_) {
        case Command: return cdbPos_ < cdbLen_;
        case DataOut: return xferPos_ < xfer_.size();
        case DataIn:  return xferPos_ < xfer_.size();
        case Status:  return status_ready_;
        case MsgIn:   return msg_ready_;
        default:      return false;
    }
}
```

Once `/REQ` correctly dropped during `/ACK`, the ROM's send loop completed normally, the real CDB arrived intact, and the target began reading and returning genuine block data. This is the fix referenced throughout this page as the reason the rest of the stack was even reachable — see [[Clean-Room Methodology]] for the broader lesson it taught (when the ROM appears to misbehave, suspect the model first).

### The Boot Command Set

The disk target answers the minimum SCSI-2 command set a boot ROM needs:

| Opcode | Command | Behavior |
|---|---|---|
| `0x00` | Test Unit Ready | GOOD if a disk is present, else CHECK CONDITION |
| `0x03` | Request Sense | returns the last sense key |
| `0x12` | Inquiry | direct-access device, SCSI-2, vendor/product/revision strings |
| `0x1A` | Mode Sense (6) | minimal 4-byte header, no pages |
| `0x25` | Read Capacity (10) | last valid LBA + 512-byte block size |
| `0x08` | Read (6) | reads blocks starting at the CDB's 21-bit LBA |
| `0x28` | Read (10) | reads blocks starting at the CDB's 32-bit LBA |
| `0x0A` | Write (6) | accepts a Data Out transfer and commits it to the backing image |
| `0x2A` | Write (10) | as above, 32-bit LBA |
| anything else | — | CHECK CONDITION (illegal request) |

A read whose LBA falls outside the media returns CHECK CONDITION rather than letting the bus stall waiting for data that will never come — an easy trap for a first-pass model to fall into.

The disk also only exposes itself to the bus at all once its image actually carries a valid Driver Descriptor Map signature at block 0 (see below); a bare, unformatted volume is deliberately left invisible to the SCSI boot scan rather than engaging it and hanging on a disk the ROM has no driver for.

## The Apple Disk Layout

The disk image the ROM sees is laid out exactly the way a real Apple hard disk is:

```
block 0            Driver Descriptor Map   (DDM,  signature 'ER' = 0x4552)
block 1            Apple Partition Map entry: Apple_partition_map (describes the map itself)
block 2            Apple Partition Map entry: Apple_Driver43       (the disk's own 68k driver)
block 3            Apple Partition Map entry: Apple_HFS            (the volume)
blocks 4..4+N-1     the 68k driver (N blocks)
blocks 4+N..end     the HFS volume
```

All multi-byte fields are big-endian, matching real Apple disk structures.

### Driver Descriptor Map (block 0)

| Field | Offset | Value |
|---|---|---|
| `sbSig` | 0 | `'ER'` (`0x4552`) |
| `sbBlkSize` | 2 | 512 |
| `sbBlkCount` | 4 | total blocks in the image |
| `sbDrvrCount` | 16 | 1 |
| `ddBlock` | 18 | first block of the driver partition |
| `ddSize` | 22 | driver size, in blocks |
| `ddType` | 24 | `0x0001` (Macintosh SCSI driver) |

### Apple Partition Map Entries (blocks 1–3)

| Field | Offset | Meaning |
|---|---|---|
| `pmSig` | 0 | `'PM'` (`0x504D`) |
| `pmMapBlkCnt` | 4 | number of map entries (3) |
| `pmPyPartStart` | 8 | this partition's first physical block |
| `pmPartBlkCnt` | 12 | this partition's length, in blocks |
| `pmPartName` | 16 | 32-byte partition name |
| `pmParType` | 48 | 32-byte partition type string (e.g. `Apple_HFS`) |
| `pmPartStatus` | 88 | valid / allocated / in-use / readable / writable / mount-at-startup flags |
| `pmBootSize`, `pmBootAddr`, `pmBootEntry`, `pmBootChecksum` | 96–116 | driver partition only: load size, load address, entry offset, and the checksum the ROM validates before running it |

Partition status flags: `kPartValid = 0x1`, `kPartAlloc = 0x2`, `kPartInUse = 0x4`, `kPartBootable = 0x8`, `kPartReadable = 0x10`, `kPartWritable = 0x20`, `kPartMountAtStartup = 0x40000000`.

One detail here cost real debugging time to get right: the **Apple_Driver43** partition carries `pmBootSize`/`pmBootChecksum` (so the ROM's driver-install checksum check passes) but must **not** carry the `kPartBootable` status flag — setting it makes the ROM try to *boot* that partition (jump into it as startup code) instead of merely installing it as a disk driver, which crashes. The **Apple_HFS** partition instead carries `kPartMountAtStartup`, so it mounts automatically as a data volume rather than being treated as bootable itself.

## The ROM's Driver-Load Path

The Classic ROM's own boot code was fully reverse-engineered to make this work, by disassembly and by matching its behavior against constructed test images. The path from "found a disk" to "running its driver":

| Address | What happens there |
|---|---|
| `$404092` | Boot code reads block 0 and parses the Driver Descriptor Map |
| `$4041D4` | The ROM's own `READ(6)` block routine — reads the DDM, the partition map, and the driver itself; later reused, unmodified, by OpenMac's own driver (see below) |
| `$404120` | Partition-map path: matches the `Apple_Driver43` entry by name and type, and cross-checks its `pmPyPartStart`/`pmPartBlkCnt` against the DDM's `ddBlock`/`ddSize` |
| `$40427C` | Validates the loaded driver bytes against `pmBootChecksum` with a rotate-add checksum |
| `$4041AE` | Finds the `Apple_HFS` partition entry by its type string |
| `$404110` | `JSR`s the driver at partition offset 0 — **raw installer code, not a `DRVR` resource** — with `A0` = the `Apple_HFS` partition entry, `A3` = the loaded driver |

The checksum at `$40427C` is a simple rotate-add over the driver's `pmBootSize` bytes, with a special case for an all-bits-cancel-out result:

```
D0 = 0
for each of pmBootSize bytes b:
    D0 = D0 + b
    D0 = ROL.W(D0, 1)
if D0 == 0: D0 = 0xFFFF
compare D0 against pmBootChecksum
```

which OpenMac's own image builder computes identically, so a driver it writes always validates:

```cpp
inline u16 driverChecksum(const std::vector<u8>& driver) {
    u16 sum = 0;   // matches ROM $40427C: sum += byte; ROL.W #1; and 0 -> 0xFFFF
    for (u8 b : driver) { sum += b; sum = static_cast<u16>((sum << 1) | (sum >> 15)); }
    return sum ? sum : static_cast<u16>(0xFFFF);
}
```

## The Clean-Room 68k Disk Driver

The bytes at the driver partition are not a Resource Manager `DRVR` resource loaded the normal way — the ROM `JSR`s straight into them as raw installer code. OpenMac's driver blob therefore contains two things back to back: a one-shot **installer** at offset 0 (what the ROM actually calls), and a real **`DRVR`** header plus routines a little further into the blob, which is what the installer wires up for all *future* Device Manager calls.

### The Installer

The installer's job is to hand-build a Device Control Entry (DCE) and a unit-table slot pointing at it — exactly the way the ROM's own driver-install code does it, confirmed field-for-field against the ROM's own `.Sony` DCE with the debugger's structure dump. The one non-obvious wrinkle is that a unit-table entry is not a raw pointer to the DCE: it is a **locked Handle** — a pointer to a small master-pointer cell (with the lock bit set) that in turn points at the DCE, matching the classic Memory Manager's own handle convention. Skipping that indirection is a subtle enough mistake that it can look correct until the Device Manager tries to dereference the slot the way it actually does.

```asm
; A0 in: the Apple_HFS partition-map entry the ROM matched
LEA     drvr(PC),A2            ; A2 = &DRVR header (offset 0x5C in this blob)
MOVE.L  8(A0),D3               ; D3 = pmPyPartStart, before A0 is clobbered
MOVE.L  #$30,D0                ; sizeof(DCE)
_NewPtr,Sys,Clear              ; A0 = new DCE
MOVEA.L A0,A3                  ; A3 = DCE
MOVE.L  D3,$14(A3)             ; DCE.dCtlStorage = partition's physical start block
MOVEQ   #4,D0
_NewPtr,Sys,Clear              ; A0 = new master-pointer cell (the Handle body)
MOVEA.L A0,A4                  ; A4 = handle
MOVE.L  A3,D0
ORI.L   #$80000000,D0          ; set the locked-master-pointer flag
MOVE.L  D0,(A4)                ; *handle = flagged DCE pointer
MOVEA.L ($011C).W,A1           ; A1 = UTableBase
MOVE.L  A4,4(A1)                ; UTableBase[1] = handle  (unit-table slot for refNum -2)
MOVE.L  A2,(A3)                 ; DCE.dCtlDriver = &DRVR
MOVE.W  #$4F20,4(A3)            ; DCE.dCtlFlags = NeedLock|Read|Write|Ctl|Stat|dOpened
MOVE.W  #-2,$18(A3)             ; DCE.dCtlRefNum = -2
MOVEQ   #30,D0                  ; sizeof(DrvSts)
_NewPtr,Sys,Clear                ; A0 = new DrvSts
MOVE.B  #1,4(A0)                 ; dsInstalled = 1
MOVE.B  #8,3(A0)                 ; dsDiskInPlace = 8 (non-ejectable)
MOVEA.L A0,A1
MOVE.L  #$0004FFFE,D0            ; (drive 4 << 16) | refNum -2
LEA     6(A1),A0                 ; &dsQLink
_AddDrive
RTS
```

Device Control Entry fields it sets up:

| Field | Offset | Value | Meaning |
|---|---|---|---|
| `dCtlDriver` | `0x00` | pointer to the `DRVR` header | how the Device Manager finds Open/Prime/Control/Status/Close |
| `dCtlFlags` | `0x04` | `0x4F20` | `dNeedLock \| dReadEnable \| dWritEnable \| dCtlEnable \| dStatEnable \| dOpened` — mirroring the ROM's own `.Sony` driver, whose static `drvrFlags` is `0x4F00` |
| `dCtlStorage` | `0x14` | the HFS partition's physical start block | lets Prime turn a partition-relative block number into an absolute LBA |
| `dCtlRefNum` | `0x18` | `-2` | this driver's reference number (unit table index 1) |

`UTableBase` is the low-memory global at `$011C`; the driver's own `_AddDrive` call registers **drive 4**, reference number `-2`.

### The DRVR

| Field | Offset | Value |
|---|---|---|
| `drvrFlags` | `0x00` | `0x4F00` |
| `drvrOpen` | `0x08` | `0x1A` |
| `drvrPrime` | `0x0A` | `0x1E` |
| `drvrCtl` | `0x0C` | `0x76` |
| `drvrStatus` | `0x0E` | `0x7E` |
| `drvrClose` | `0x10` | `0x86` |
| `drvrName` | `0x12` | Pascal string `".ScsiHD"` |

Open and Close are no-ops (the DCE is pre-marked open by the installer). Control and Status simply accept and complete successfully. All the real work is in Prime.

### Prime: The Read Path

Prime is called by the Device Manager with `A0` = the I/O parameter block and `A1` = the DCE. It converts the request's byte offset and byte length into a block number and block count, adds the partition's starting block, and — for a read — reuses the ROM's own `$4041D4` block-read routine rather than reimplementing a SCSI transaction from scratch:

```asm
MOVE.L  A1,-(A7)                ; save the DCE -- $4041D4 clobbers A1
MOVE.L  D3,-(A7)
MOVE.L  D4,-(A7)
MOVE.L  D5,-(A7)
MOVE.L  D6,-(A7)
MOVE.L  A2,-(A7)
MOVE.L  $2E(A0),D3               ; ioPosOffset (bytes)
LSR.L   #8,D3
LSR.L   #1,D3                    ; D3 = block within the partition (/512)
ADD.L   $14(A1),D3               ; + dCtlStorage -> absolute LBA
MOVE.L  $24(A0),D2               ; ioReqCount (bytes)
LSR.L   #8,D2
LSR.L   #1,D2                    ; D2 = block count
MOVEA.L $20(A0),A2                ; ioBuffer -> A2
MOVE.L  $24(A0),$28(A0)           ; ioActCount = ioReqCount
MOVE.W  $06(A0),D0                ; ioTrap: _Read = $A002, _Write = $A003
BTST    #0,D0                    ; odd trap number => write
BEQ.S   .read
MOVEQ   #0,D0                    ; write: accept (see Current Status below)
BRA.S   .done
.read:
MOVEQ   #0,D5                    ; SCSI target ID 0
MOVE.L  #512,D4                  ; block size (multiplied to a byte count inside $4041D4)
JSR     $004041D4                ; the ROM's own SCSI READ(6); result in D0
.done:
MOVEA.L (A7)+,A2
MOVE.L  (A7)+,D6
MOVE.L  (A7)+,D5
MOVE.L  (A7)+,D4
MOVE.L  (A7)+,D3
MOVEA.L (A7)+,A1                 ; restore the DCE ($4041D4 clobbered it)
MOVEA.L (jIODone).W,A0           ; A1 = DCE, D0 = result
JMP     (A0)                     ; IODone dequeues the request and sets ioResult
```

The parameter-block fields it reads are the standard Device Manager `IOParam` layout (Inside Macintosh):

| Field | Offset | Used for |
|---|---|---|
| `ioTrap` | `0x06` | which trap got us here — bit 0 distinguishes `_Read` from `_Write` |
| `ioResult` | `0x10` | set by IODone on completion |
| `ioVRefNum` | `0x16` | drive number |
| `ioRefNum` | `0x18` | driver reference number |
| `ioBuffer` | `0x20` | data buffer address |
| `ioReqCount` | `0x24` | requested transfer length, in bytes |
| `ioActCount` | `0x28` | actual transfer length, in bytes |
| `ioPosOffset` | `0x2E` | byte offset within the device to transfer at |

## The Device Manager's Completion Contract

This part of the ROM's behavior was not documented anywhere OpenMac could find — it was recovered entirely by disassembly, because it's the exact reason an otherwise-correct driver can still hang forever.

`_Read` and `_Write` both dispatch to `drvrPrime`. The ROM's Device Manager enqueues the parameter block onto the DCE's I/O queue (`dCtlQHdr`), marks the driver active, and `JSR`s Prime directly with `A0` = the parameter block and `A1` = the DCE. **When Prime returns, the Device Manager does not set `ioResult` itself** — at ROM address `$402F28` it branches around that write entirely. A driver that just `RTS`s leaves the request's `ioResult` permanently at `1` (`ioInProgress`), and whatever called `_Read` — in this case, the File Manager trying to mount the volume — waits forever.

The driver has to complete the request itself, by jumping through the low-memory `jIODone` vector at `$08FC` (which resolves to `$402E06` on this ROM) with `A1` = the DCE and `D0` = the result code. `IODone` reads the queue head from `8(A1)`, writes that request's `ioResult`, and dequeues it.

A subtle bug fell directly out of this contract: the ROM's own `$4041D4` read routine clobbers `A1` as a side effect of doing its job. Since Prime needs `A1` = DCE at the very end to call `IODone`, the driver has to explicitly save `A1` across the call and restore it afterward. Miss that, and `IODone` dereferences whatever `$4041D4` happened to leave in `A1` instead of the DCE — it finds no matching request, does nothing, and the mount hangs indefinitely with `ioResult` stuck at `1`. The save/restore pair bracketing the whole Prime routine above (`MOVE.L A1,-(A7)` / `MOVEA.L (A7)+,A1`) is there specifically for this reason.

## Reusing the ROM's Own SCSI Read Routine

Rather than writing a second SCSI Manager transaction from scratch, the driver's Prime calls directly into the ROM's own block-read routine at `$4041D4` — the same routine the boot code itself used to read the Driver Descriptor Map, the partition map, and the driver in the first place.

| Register | Meaning |
|---|---|
| `D3` (in) | starting LBA |
| `D2` (in) | block count |
| `D4` (in) | block size in bytes (512), multiplied internally into a total byte count |
| `D5` (in) | SCSI target ID |
| `A2` (in) | data buffer |
| `D0` (out) | result code |

Internally, it builds a Command Descriptor Block at low-memory `$09FA` and drives the SCSI Manager through `_SCSIDispatch` (`$A815`) using these selectors:

| Selector | Value |
|---|---|
| `SCSIGet` | 1 |
| `SCSISelect` | 2 |
| `SCSICmd` | 3 |
| `SCSIComplete` | 4 |
| `SCSIRead` | 5 |

— driving a Transfer Instruction Block with `scInc = 1` (advance the buffer pointer after each byte) and `scStop = 7` (stop on completion).

## Current Status

- The HFS volume **mounts over the emulated SCSI bus on the first attempt**: `_MountVol` returns result `0x0000`.
- Runtime file reads **genuinely traverse the SCSI bus end to end** — real Selection sequences, real Command Descriptor Blocks, and thousands of Data-In bytes have been observed flowing through the NCR 5380 model, not a host-side shortcut standing in for the disk.
- **Writes are the next phase.** The driver's Prime currently accepts a `_Write` call and completes it successfully without actually issuing a SCSI `WRITE(6)` — the controller model itself already supports a full write data phase, but the 68k driver doesn't drive it yet, and persisting a write back through to the host-side disk image afterward is separate hardening work still in progress. This page will be updated once write persistence lands.

## Development History

For the full reverse-engineering account, see [[Clean-Room Methodology]]; the phase-by-phase shape of the SCSI bring-up specifically was:

- **Register-accurate controller.** The 8-register file, with correct per-register read/write semantics and reset behavior, was built and verified first — the ROM's own self-test routine took its success path only once the model matched.
- **Bus phase state machine.** A full Bus Free → Arbitration → Selection → Command → Data → Status → Message In state machine, plus a selectable disk target answering the boot command set, confirmed the ROM would arbitrate, walk target IDs downward, select a target, and issue commands, with no regression to the already-working floppy and ROM-disk boot paths.
- **The `/REQ`-during-`/ACK` fix.** Described above in full — the single fix that turned an apparently-garbage command into the exact valid command the ROM had built, and the fix that made everything downstream of it possible.
- **The Apple disk layout.** Confirmed the ROM reads block 0, finds the driver descriptor, reads the driver partition, and walks all three partition-map entries correctly.
- **The ROM's driver-load path, fully reverse-engineered.** The `$404092` → `$4041D4` → `$404120` → `$40427C` → `$4041AE` → `$404110` chain above, including the rotate-add checksum and the discovery that the driver partition must *not* carry the bootable status flag. The installer ran for the first time here, confirmed with a marker write to a known address.
- **The DCE install.** The obvious approach — calling the ROM's own `_DrvrInstall` trap — did not actually populate the unit table; dumping the unit table with the debugger showed the target slot still empty even after the trap reported success. The fix was to build the Device Control Entry and its unit-table handle by hand, mirroring the ROM's own `.Sony` DCE layout field-for-field, which is the installer documented above. That unblocked the mount.
