# Debugging and Tooling

None of the reverse-engineering documented elsewhere in this wiki would have been tractable by staring at a running screen. OpenMac's actual debugging tools are two headless command-line programs that run a machine for a chosen number of frames and report, in as much structured detail as asked for, exactly how far it got and what happened along the way:

- **`openmac_trace`** (from `tests/boottrace/main.cpp`) drives the Macintosh Classic.
- **`openmac_trace040`** (from `tests/boottrace040/main.cpp`) drives the [[Quadra 650]].

Everything in [[SCSI Hard Disk]], [[Boot Process]] and every Quadra page was diagnosed and verified through these, not through visual inspection of the emulated screen.

## Running It

```
openmac_trace --rom <path> [--floppy <path>] [--frames N] [--ram-mb M] [flags...]
```

With no flags beyond `--rom`, it runs the requested number of frames and prints periodic PC/status lines, a summary of key low-memory globals, ADB and (if attached) SCSI statistics, and a rolling access log of unmapped or otherwise notable bus activity — enough to sanity-check a change before reaching for a more targeted flag below.

## Flags

**Bring-up basics**

| Flag | Effect |
|---|---|
| `--rom PATH` | ROM image to run (required) |
| `--floppy PATH` | insert a floppy image before boot |
| `--harddisk-blank N` | attach a blank N-MB hard disk |
| `--harddisk-format N` | attach an N-MB hard disk, pre-formatted with an HFS volume |
| `--frames N` | how many frames to run |
| `--ram-mb M` | RAM size |
| `--dump-screen PATH` | write the final frame to a BMP |

**Device Manager / driver tracing**

| Flag | Effect |
|---|---|
| `--trace-devio` | logs every Device Manager I/O call (Open/Close/Read/Write/Control/Status/KillIO) directed at the hard disk (by reference number or drive number), decoding the parameter block on entry and printing the completion result once the trap returns — the single most useful flag for the SCSI bring-up, since it shows a mount's entire read conversation and every completion code without guessing |
| `--trace-traps` | logs every A-line trap, with parameter-block decoding for I/O traps |
| `--break-trap N` | on a matching trap, dumps registers, the drive queue, and the full unit table |
| `--trace-os-traps` | logs Memory Manager allocation traps and flags a NIL result — the classic origin of a later crash |

**CPU-level tracing**

| Flag | Effect |
|---|---|
| `--trace-pc ADDR` / `--trace-count N` | disassembles N instructions starting once execution reaches ADDR |
| `--trace-to ADDR` | single-steps and dumps a call trail once PC reaches ADDR (or looks like it has run away) |
| `--trace-branches` | logs every branch/jump/return with its target, symbol-resolved |
| `--trace-irq` | logs every interrupt taken, decoded to its VIA source (T1/T2/SR-ADB/CB1/CA1-VBL/CA2) |
| `--trace-adb` | logs ADB bus activity: commands, state transitions, shifted bytes |
| `--break-pc ADDR` / `--break-if COND` / `--break-count N` | conditional breakpoint (`D0==5`, `A0!=0`, `[B30]==0`) with register dump and backtrace |
| `--watch-mem ADDR` / `--watch ADDR` | reports every time a 32-bit memory location changes and which PC changed it |
| `--step-over ADDR` / `--step-out ADDR` | runs to ADDR, then steps over a call (reporting the register delta) or steps out of the current routine |
| `--disasm ADDR N` | disassembles N instructions at a fixed address, no execution |

**Structured state dumps**

| Flag | Effect |
|---|---|
| `--lowmem` | dumps named low-memory globals, the drive queue, the unit table, the Time Manager queue, and the VIA registers |
| `--dump-mem ADDR LEN` | hex + ASCII memory dump |
| `--dump-struct ADDR NAME` | decodes a named Mac OS structure at ADDR field-by-field (`TMTask`, `QHdr`, `IOParam`, `DCE`, `DrvSts`), resolving any field that holds an address to its nearest known symbol |
| `--check-heap` | walks the current heap zone and flags the first corrupt-looking block header |

**Scripted scenarios**

| Flag | Effect |
|---|---|
| `--boot-disk` | holds the Cmd-Opt-X-O combination through boot-device selection |
| `--force-rom` | forces the ROM-disk boot path directly |
| `--mouse-walk` / `--boot-nudge` | drives synthetic mouse input during specific boot windows, to reproduce and verify input-during-boot issues |
| `--key-test` | injects a key event post-boot and reports whether KeyMap and the ADB stat counters moved |
| `--swap-floppy PATH` | boots, then swaps in a second floppy image and reports whether the volume queue grew |

## The Quadra tool

`openmac_trace040` grew a different instrument set, because the questions the
Quadra asked were different: not "did this trap run?" but "which of six branches
into this error exit was taken, and which register was already wrong when it
got there?"

```
openmac_trace040 --rom <path> [--harddisk <img>] [--ram-mb N] [--monitor G P] [--frames N] [flags...]
```

**Machine setup**

| Flag | Effect |
|---|---|
| `--harddisk` / `--harddisk2` / `--cd` | attach a disk to a SCSI seat, or a disc |
| `--dropbox DIR` / `--dropbox-add FILE` | serve a host folder as a volume, and drop a file into it mid-run |
| `--monitor GROUNDED PAIRS` | which display is plugged into the video port |
| `--pram FILE` / `--save-pram FILE` | load and save the battery. Two runs of the pair are what prove a control-panel setting is still there next time |
| `--ram-mb N` | ⛔ run the size the *user* runs. Two bugs hid behind an 8 MB default and appeared only above 16 MB |
| `--make-hd SRC DST MB` / `--make-blank` | build a bootable or blank volume |

**Seeing the state**

| Flag | Effect |
|---|---|
| `--diag` | the diagnostic snapshot: the CPU's recent-PC ring **and the count of distinct addresses in it** (a handful = a wait loop, 128 = healthy), then low memory, then every device's latched state |
| `--drivers` | every driver in the unit table, by name, with its handle, DCE, flags and DRVR pointer |
| `--disks` | every mounted volume, every drive queue entry, and whether a medium is actually seated |
| `--gestalt` | what the machine says about itself — including `'addr'`, which is how you ask whether 32-bit addressing is on |
| `--dump-range LO HI FILE` / `--find HEX` | guest memory out to a file, or scanned for bytes |

**Finding the moment it went wrong**

| Flag | Effect |
|---|---|
| `--fault-trail N [SITES]` | the last N instructions **before** an access fault, with registers. `--trail` runs forward from an address you already suspect; when a register is already wrong by the time it faults, the question is where it turned over, and that is behind the fault |
| `--back-trail PC N [SITES]` | the same ring, dumped when execution *reaches* an address instead of when it faults |
| `--io-trace FROM TO PCLO PCHI BUDGET` | every device access a given range of code makes in a frame window. The PC filter is what makes it readable — the ROM's own interrupt traffic drowns a driver's few dozen accesses |
| `--watch-mem ADDR [LEN] [BUDGET]` | every write to an address, **with the PC that made it** |
| `--fp-trail PC N` | the last N floating-point instructions before an address is reached, each with the FP0/FPSR it left. Fires only after the address is hit 100,000 times, so a busy routine passes and a stuck one trips it |
| `--disasm ADDR N` / `--disasm-live ADDR N` | a listing off the power-on bus, or one taken at the end of a run so code the System loaded into RAM can be read |

**Driving the guest**

`--click X Y`, `--dclick`, `--drag`, `--drag3` (hierarchical submenus) and
`--wiggle` drive the real pointer through ADB, closed-loop on the low-memory
mouse position. Steps stay at three pixels or fewer, because the System's
pointer **acceleration** makes larger ones oscillate and miss. A screenshot is
taken after each click, and for a drag it is taken **while the button is still
held** — the only moment an open menu is on screen to read positions from.
Media are ordered script steps too: `--insert`, `--eject-now`, `--reinsert`,
`--wait`, `--floppy-at`, `--save-floppy`, `--save-hd`, `--shutdown`.

### A worked example

The 32-bit addressing failure on [[Quadra 650]] took four of these in sequence,
and no guesswork:

1. `--diag` with and without `--pram` — one run reaches the Finder, the other
   sits at IPL 7 with a frozen tick count.
2. Comparing the two runs' periodic PC samples narrowed the divergence to a
   sixty-frame window.
3. `--back-trail` on the faulting instruction printed the forty instructions
   into it, and showed the exact instruction where an address register went from
   clean to `$8000DDE0`.
4. `--watch-mem` on the address that instruction loaded from named the **PC that
   wrote the bad value** — and it was in guest RAM, not ROM, which is what
   identified the culprit as code this project had planted rather than anything
   Apple shipped.

### Starting from a saved state

Every machine's tool can stop and go on later: `openmac_trace` (Classic),
`openmac_trace030` (IIfx), `openmac_trace040` (Quadra 650) and
`openmac_trace950` (the same kind of tool for the [[Quadra 950]]).
`--save-state FILE` writes the whole running machine when the run ends and
`--load-state FILE` starts from one. On the Classic and the two Quadras
`--save-state-at FRAME FILE` writes it before that frame runs, and frame
numbers go on from the state's own.

A state holds the processor, RAM, every chip, both hard disks' contents and the
floppy in the drive, in the format of the IIfx's checkpoints. It loads only into
a machine built the same way, and says what is different when it refuses:

| Machine | Has to match |
|---|---|
| Classic | ROM, RAM, external floppy drive, CD-ROM drive, network adapter |
| IIfx | ROM, the video card's ROM, RAM |
| Quadra 650 | ROM, RAM, monitor |
| Quadra 950 | ROM, RAM, video RAM, monitor, SCSI layout |

A CD is the loader's to put back.

The test of a saved state is that nothing can tell it was used. On each of the
four machines a resumed run ends in a state that is byte for byte the
uninterrupted run's: resumed in the middle of a startup on the Classic and the
two Quadras, at the Finder's desktop on the IIfx, and on the Quadra 950 also at
the desktop with a volume put away afterwards and under Mac OS 8.1.

The app takes the same file: `OPENMAC_STATE=FILE` starts the session's first
machine from it, which is how a window test begins at a desktop in seconds
instead of at power-on.

### When the guest can take a call

`--call-census` (IIfx and both Quadra tools) prints, for each second of the
run, how many event calls and Resource Manager reads the guest made with
interrupts open and the longest stretch of frames without an event call. These
are the moments the machine runs a call of its own on the guest (see
[[Boot Process]]): an idle Mac OS 8.1 Finder makes an event call every five
frames, an idle System 7.5 Finder once a second, and a startup makes none
until the Finder is up. `--guest-restart-at-frame N` (IIfx) and
`--guest-restart-at N` (Quadras) have the guest restart itself, the road
Special > Restart takes.

## The IIfx tool

`openmac_trace030` drives the [[Macintosh IIfx]] and, through it, the second
processor on the [[Display Card 8-24 GC]]. Its questions were different again:
not "which 68k branch" but "which Am29000 instruction, on which card address,
under which host command, and what did the *other* processor see?"

```
openmac_trace030 <IIfx.ROM> [frames] [disk.img] [ram-mb] [floppy.img|none] [out.ppm|no-frame]
                 --native-storage --video-rom <8-24 GC declaration ROM> [--load-pram file [--pram-poke 8A:05]] [flags...]
```

Runs are deterministic, so a boot is a hash: every gate on the card page is a
framebuffer hash and a machine-state hash from this tool.

**Card instruments** (all report at the end of a run)

| Flag | Effect |
|---|---|
| `--trace-gc-pc HEX [--trace-gc-pc-hits N]` | count hits on one card pc; the first 32 hits' instruction numbers are printed, so a later run can be aimed at instruction N exactly |
| `--flight-gc START COUNT REG FILE` | per-instruction flight recorder from card instruction START: pc, gr1, rab/rfb and one watched physical register per line — a transfer trail (every non-sequential pc) reduced from it is how both card bugs were walked back |
| `--snap-gc-pc PC:REG` | ring of a register's value each time PC executes (gr1/value/rfb/rab, with instruction stamps) |
| `--tap-gc-addr-range LO:HI` / `--tap-gc-addr-writes LO:HI` / `--tap-gc-pc-range LO:HI` | ring of card data accesses touching an address window (or writes only, or issued from a pc window), each stamped with the instruction number — the writes-only tap is what showed the accessibility mask's single writer |
| `--watch-gc-vram HEX` | who writes one physical VRAM byte: pc, value and the call trail for each write — the tool that named the routine painting a given pixel |
| `--watch-gc-register HEX` / `--watch-gc-doorbell HEX` | writes to one physical Am29000 register; the card's bus-master writes to one Macintosh long |
| `--profile-gc-range LO:HI` | execution histogram over a card pc window |
| `--dump-gc-sram` / `--dump-gc-dram` / `--dump-gc-binary OFF SIZE FILE` | dump card memories to files (the raw material for the disassembler) |
| always | first-phantom-access trail (call trace and registers at the first write past populated DRAM), call-trace and timer-write rings, TLB and window dumps, unknown-access census, and a per-instruction "recent instructions" ring |

**Driving the desktop**

| Flag | Effect |
|---|---|
| `--mouse-goto-at-frame N X Y` | from frame N, nudge the pointer a few pixels per frame until the guest's own `Mouse` low-memory global reads (X, Y) — closed loop, because System 7's acceleration makes relative moves land anywhere |
| `--mouse-drag-to-at-frame N X Y` | the same with the button held: a drag |
| `--input-at-frame N DX DY up\|down` / `--key-at-frame N CODE up\|down` | raw motion/button and ADB key events |
| `--frame-timeline PREFIX FIRST LAST` | save every frame whose framebuffer hash changed (up to 256), plus a CSV of per-frame hashes — how the startup rocket and the Monitors control panel were watched |
| `--load-state` / `--save-state` | checkpoint and resume, so a scripted click starts from a booted desktop in seconds |
| `--disk2 FILE [--disk2-read-only] [--save-disk2 FILE]` | a second SCSI disk on ID 1 (drive 5) — a bare HFS volume is wrapped with a driver partition like the boot disk, a whole SCSI image keeps its own; on the bus before the ROM's startup scan, so its driver loads and the System mounts it itself |
| `--watch-trap 0xA004 [--watch-trap 0xA005 ...]` | print every hit of the named A-line traps with the Device Manager parameter block at A0 (`ioRefNum`, `csCode`, `csParam`) — how the 8•24 GC INIT's `_Open`/`_Control`/`_Status` conversation with its driver was read; opcodes take a `0x` prefix |
| `--checkpoint-at-pc HEX FILE` | save a checkpoint (and print D0–A7) the first time the 68030 reaches an address; arm it from a checkpoint taken after the moment of interest, since an address in RAM is reused by earlier code |
| `--host-profile` | sample the tool's own instruction pointer (dbghelp symbols) and print the hottest functions — the speed work's instrument |

### A worked example

The 24-bit boot's failure took three of these:

1. `--trace-gc-pc` on the card's activate handler gave the instruction number
   of the first activation.
2. `--flight-gc` from that instruction, reduced to its transfer trail, showed
   the activation running ten thousand instructions and then jumping through
   the Unaligned Access vector into the kernel's fatal restart — not a park, a
   panic.
3. `--snap-gc-pc` on the copy routine's source register showed the address it
   was asked to copy from: **1**, every round — the value a delay-slot argument
   load had failed to overwrite because its TLB miss was never restarted. That
   is a processor-core fact, and the fix is on [[CPU Am29000]].

## Instruments that lie

A wrong instrument is worse than none, because it is believed. Four traps found
the hard way, all of them worth checking before trusting a result:

- **Check a log for truncation before reading its tail as a state.** The device
  access log caps at 4,000 entries. It filled up mid-read, and the last thing in
  it looked exactly like an endless poll of the SCSI chip — a whole session was
  spent chasing that. A targeted watch on the same address found zero hits.
- **Drain every phase, not just the one you were looking at.** The audio
  recorder pulled samples only during the boot loop, so a sound played during
  the click-driving phase could not possibly appear in the recording. That
  produced "sound is silent" twice from a recording that never had it.
- **A diagnostic must read model state, never a device's `read()`.** Reading the
  sound chip's status register clears its latch and reading the SCC advances its
  register pointer — an observer built out of device reads changes what it is
  reporting.
- **Frame-boundary samples are biased**, because the boundary *is* the vertical
  blank. Every sample lands in the interrupt dispatcher, which makes an idle
  machine and a busy one look identical.

And one about the guest rather than the tool: **order a late crash against what
the application was doing before calling it debris.** A bus error dismissed once
as a "post-quit straggler" turned out to be the installer drawing its
insert-the-next-disk dialog — it had not finished at all, and the traps after
the fault were the System closing a dead application's files.

## The Debugger Primitives

The tracing flags above are all built on a small set of reusable primitives in `core/include/openmac/debugger.hpp` (namespace `openmac::dbg`), also available to the shell's own debug view:

- `dumpRegs`, `dumpLowMem`, `dumpMem`, `disasm`, `dumpBacktrace`, `checkHeap`
- `dumpTimerQueue`, `dumpVia`
- `dumpDriveQueue` — walks the drive queue and lists each mounted drive
- `dumpUnitTable` — walks the unit table and shows each driver's DCE (flags, reference number, and I/O queue), which reveals whether a driver is stuck busy with a request it never completed
- `dumpStruct` — field-by-field decode of `TMTask`, `QHdr`, `IOParam`, `DCE`, or `DrvSts`
- `symbolFor` — resolves an address to its nearest known low-memory global or OS trap name, so a trace reads as a named symbol instead of a bare hex address
- `describeIOTrap` — one-line summary of an I/O trap and its parameter block, shared by `--trace-traps` and `--trace-devio`

## The Lesson: Structured Dumps Beat Single-Bit Markers

The instinctive first move when a piece of hand-assembled 68k code either does or doesn't run is to drop a marker: write a known byte to a known scratch address, then check afterward whether it's there. That technique appears throughout the SCSI driver's development and is genuinely useful for one narrow question — *did control reach this exact instruction?*

It stopped being enough once the question became *why did the mount not complete after the driver clearly ran?* A marker byte can't show a queue state, a Device Control Entry's flags, or which of several mount attempts actually reached the driver versus bounced off an error earlier. That is the class of question `--trace-devio` and `dumpUnitTable`/`dumpDriveQueue` answer directly: when the disk driver's installer appeared to run correctly but the volume still wouldn't mount, dumping the unit table showed, in one shot, that the target slot the ROM's own `_DrvrInstall` trap was supposed to fill was still empty — the installer had run, the marker had proved that much, but the one ROM trap it depended on had silently not done its job. That single structured dump turned "the driver runs but nothing happens" into a precise, fixable diagnosis — build the Device Control Entry and unit-table handle by hand instead of trusting `_DrvrInstall` — in a way no amount of additional marker bytes would have. See [[SCSI Hard Disk]] for the full account.
