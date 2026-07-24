# Disk, IWM, and the .Sony Replacement

OpenMac's floppy support does not emulate the IWM controller's GCR bit-stream encoding or physical head-stepping. Instead it intercepts the ROM's own `.Sony` disk driver at its four routine entry points and services a raw sector image directly — the same high-level approach mature Mac emulators take, and the reason OpenMac can mount floppy images larger than an original 400K/800K disk without any special-casing (I/O runs by byte offset and length, not physically-encoded track geometry). A minimal IWM model still exists underneath for the handful of sense lines the ROM checks before it will even try the driver. (The hard disk used to ride this same interception too, as a second fixed drive; it has since been superseded by the from-scratch SCSI stack — see [[SCSI Hard Disk]] — with this page's driver-interception approach kept as the floppy's permanent mechanism and the HD's historical/fallback one.)

## Locating the Driver

The ROM's `.Sony` `DRVR` resource is found by scanning the ROM image for its Pascal name and validating the header that precedes it:

```cpp
static const u8 name[6] = {0x05, '.', 'S', 'o', 'n', 'y'};   // Pascal length byte + ".Sony"
// header starts 18 bytes before the name; its four routine offsets must all be
// small and in-range (< 0x2000) -- this is what distinguishes the real DRVR
// header from incidental matches of the same name string elsewhere in the ROM.
```

Once found, the four routine addresses (`drvrOpen`, `drvrPrime`, `drvrCtl`, `drvrStatus`, each a 16-bit offset from the header) become the PCs `Machine::trySonyTrap()` watches for on every instruction step, dispatching to `sonyOpen`/`sonyPrime`/`sonyControl`/`sonyStatus` in place of the ROM's own code whenever execution lands on one of them.

## The Minimal IWM

The ROM still pokes actual IWM registers before it trusts the driver enough to open it, so a small model of the chip's line-toggle interface sits underneath the interception. All 16 addresses each toggle one internal line — odd addresses set, even addresses clear:

| Bits | Line |
|---|---|
| 0 | CA0 |
| 1 | CA1 |
| 2 | CA2 |
| 3 | CA3 / LSTRB |
| 4 | Motor |
| 5 | Drive select (internal/external) |
| 6 | Q6 |
| 7 | Q7 |

With Q7 off, a read returns whichever of Data/Status/Handshake the CA0-2 + Q6 combination selects; only Status is modeled (Data and Handshake return 0 — there's no encoded bitstream to read). Status decodes a 4-bit index from CA2/CA1/CA0 plus the VIA PA5 drive-select line into the classic IWM sense bits:

| Index | Sense | Meaning when asserted (0) |
|---|---|---|
| 0x1 | CSTIN | a disk is physically in the drive |
| 0x3 | WRPROT | the disk is write-protected |
| 0x5 | TK0 | head is on track 0 (hardwired true) |
| 0xE | INSTALLED | the drive is present (hardwired true) |

With Q7 on, a write is either a mode-register write (while the motor is off) or drive data; the ROM's own startup warm-up loop writes a mode value and spins reading Status until it sees that same value echoed back in bits 0-4 — so the mode register must be stored and reflected back exactly, or the ROM never gets past its own IWM warm-up and never opens the driver at all.

## The Device Manager Handlers

Structure offsets used throughout (Inside Macintosh: Devices/Files conventions):

| Field | Offset | | Field | Offset |
|---|---|---|---|---|
| `ioTrap` | 6 | | `dCtlPosition` | 16 |
| `ioResult` | 16 | | `dCtlQHdr` | 6 |
| `ioNamePtr` | 18 | | `dsWriteProt` | 2 |
| `ioVRefNum` | 22 | | `dsDiskInPlace` | 3 |
| `ioPermssn` | 27 | | `dsInstalled` | 4 |
| `ioBuffer` | 32 | | `dsSides` | 5 |
| `ioReqCount` | 36 | | `dsQLink` | 6 |
| `ioActCount` | 40 | | `dsQType` | 10 |
| `ioPosOffset` | 46 | | (`SIZEOF_DrvSts`) | 30 |

**Open** (`sonyOpen`): zeroes `dCtlPosition`, bumps the DCE's queue-header version to at least 3 (System 8 replaces the driver otherwise — a defensive detail, not currently load-bearing), plants a fake `SonyVars` pointer at low-memory `$134`, and calls `installSonyDrives()`.

**`installSonyDrives()`** registers the floppy as drive 2 via `_AddDrive`, filling in a `DrvSts` record (double-sided, SuperDrive, MFM, 1.44 MB capability flags, current disk-in-place/write-protect state), and — mirroring the real `.Sony` driver's own Open (ROM `$434778`) — installs a Time Manager spin-down task: a zeroed `TMTask` pointed at a harmless ROM `RTS`, enqueued via `_InsTime` purely so System 6's extended Time Manager patch (which walks the existing queue and re-installs every entry) doesn't address-error on an empty queue. The task is never primed, so it never actually fires.

**Prime** (`sonyPrime`) does the actual block transfer: reads copy bytes from the floppy (or hard-disk, in the legacy `.Sony`-hosted HD path) image at `dCtlPosition` into the caller's buffer; writes go the other way, rejected with a write-protect error if the image is read-only. `ioReqCount`/`dCtlPosition` are required 512-byte-aligned (`& 0x1FF` checked).

**Control/Status** (`sonyControl`/`sonyStatus`) handle eject (`csCode 7`, clears `dsDiskInPlace`), KillIO, format-list queries, and returning the raw `DrvSts` record.

## Completing Asynchronously

Exactly the same Device Manager completion contract documented in full on the [[SCSI Hard Disk]] page applies here: a queued Prime/Control/Status call must complete through the low-memory `jIODone` vector, not a plain return, or the request stays marked in-progress forever. `Machine::trySonyTrap()` implements this generically for all four routines — checking whether the call was immediate (Open), marked no-queue, or genuinely queued, and either writing `ioResult` directly or jumping through `jIODone` as appropriate.

## Post-Boot Disk Swaps

The ROM notices a disk change by **polling** the drive's sense line and status flag, not through the event manager watching for a bare "disk inserted" event. A swap has to look, to the running System, like the old disk actually left and a new one arrived: `insertFloppy` on a post-boot swap flags the drive empty for a short window, then drops the new image in and flags a disk present, and `Machine::runFrame` posts a disk-inserted event so the System re-reads the volume through `sonyPrime` — mounting it directly or posting a bare event first did not satisfy the "please insert the disk" modal; the full eject/re-insert sequence was needed.

---
*Provenance for this page's reverse-engineered facts is recorded in the [[Clean-Room Receipts]] ledger.*
