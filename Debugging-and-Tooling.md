# Debugging and Tooling

None of the reverse-engineering documented elsewhere in this wiki would have been tractable by staring at a running screen. OpenMac's actual debugging tool is `openmac_trace`, a headless command-line program (built from `tests/boottrace/main.cpp`) that runs the emulated machine for a chosen number of frames and reports, in as much structured detail as asked for, exactly how far it got and what happened along the way. Everything in [[SCSI Hard Disk]] and [[Boot Process]] was diagnosed and verified through this tool, not through visual inspection of the emulated screen.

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
