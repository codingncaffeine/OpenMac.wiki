# Quadra 650

The Quadra 650 is OpenMac's second machine: a 68040-based Macintosh with a
32-bit address space, colour video, and a wholly different I/O complement from
the [[Memory Map and Overlay|Classic]]. It is a separate `QuadraMachine` object
next to the Classic's `Machine`, sharing the file-system, disk-image and
front-end layers but none of the chip models except the two that really are the
same silicon — the VIA 6522 and the 343-0042 clock/PRAM chip.

It boots System 7.5 and 7.5.3 from a hard disk to the Finder desktop, and runs
Apple's seven-floppy 7.5 installer from beginning to end.

## What the machine is made of

| Part | Model | Page |
|---|---|---|
| CPU | 68040 @ 33.33 MHz, FPU + MMU | [[CPU 68040]] |
| Memory controller | djMEMC — RAM, ROM alias, video | this page |
| I/O bridge | IOSB — I/O window, pseudo-VIA, slot IRQs | this page |
| Video | DAFB (MEMC variant, Antelope CLUT/DAC, 1 MB VRAM) | [[Video DAFB]] |
| SCSI | NCR 53C96 with pseudo-DMA | [[SCSI 53C96]] |
| Floppy | SWIM2 SuperDrive | [[Floppy SWIM2]] |
| Serial | Zilog Z8530 SCC | [[SCC Serial]] |
| Sound | Enhanced Apple Sound Chip (EASC) | [[Apple Sound Chip]] |
| Timers, ADB | VIA1 (a real 6522) + VIA2 (IOSB's pseudo-VIA) | [[VIA 6522]], [[ADB]] |
| Clock, PRAM | 343-0042, same protocol as the Classic | [[RTC and PRAM]] |

VIA1 port A carries the 4-bit machine-ID strap; the Quadra 650 reads back
`$52` (PA6 | PA4 | PA1). Gestalt therefore answers machine type 36 with no
System Enabler needed — 7.5 knows this model natively, which is why the machine
targets 7.5 rather than 7.1.

## Address map

djMEMC owns the map. Empty space bus-errors rather than reading back as zero,
which matters: the ROM's own sizing probes depend on a failed cycle to tell them
where memory stops.

| Range | Contents |
|---|---|
| `$00000000`–`$3FFFFFFF` | RAM, up to 136 MB fitted. At power-on the ROM is overlaid at `$00000000`; the first read from native ROM space drops the overlay for good |
| `$40000000`–`$4FFFFFFF` | ROM, mirrored across the range |
| `$50000000`–`$5FFFFFFF` | IOSB I/O window (see below), mirrored |
| `$F9000000`–`$F91FFFFF` | VRAM — a 2 MB window with 1 MB populated and mirrored |
| `$F9800000`–`$F98003FF` | DAFB registers, four 256-byte blocks |
| anything else | bus error |

### The I/O window

Every device sits at a documented sub-decode of `$50F00000`:

| Offset | Device |
|---|---|
| `$00000`–`$01FFF` | VIA1 — register = `(offset >> 9) & 15` |
| `$02000`–`$03FFF` | VIA2 (IOSB pseudo-VIA) |
| `$08000`–`$08007` | MAC address PROM |
| `$0A000`–`$0B0FF` | SONIC Ethernet |
| `$0C000`–`$0DFFF` | Z8530 SCC |
| `$0E000`–`$0FFFF` | djMEMC configuration |
| `$10000`–`$100FF` | 53C96 SCSI registers |
| `$10100`–`$10103` | SCSI pseudo-DMA port |
| `$14000`–`$15FFF` | EASC sound |
| `$1E000`–`$1FFFF` | SWIM2 floppy |

The pseudo-DMA port is the one lane in the map with a behavioral rule attached
rather than just an address: touching it while the chip is not asserting DRQ is
a **real bus error on hardware** — the not-ready handshake *is* the fault, and
the driver's transfer loops are built around catching it. See [[SCSI 53C96]].

## Interrupts

IOSB priority order, driven from the device models on every state change:

| Level | Source |
|---|---|
| 4 | SCC |
| 2 | VIA2 (aggregate — slot interrupts, SCSI DRQ, sound) |
| 1 | VIA1 (timers, ADB, one-second clock tick) |

Two details cost real debugging time. VIA2 port A carries the per-slot interrupt
lines **active low**, with internal video on bit 6 — read back as all zeros it
means "every slot at once", and the ROM's dispatcher cannot identify or
acknowledge a source. And the DAFB's interrupt-clear registers fire on a **read**
as well as a write; without read-clear the condition stays pending and the slot
dispatcher storms.

## The frame loop

`QuadraMachine::runFrame` advances one 60.15 Hz frame as 370 slices of 1498
CPU cycles. Sound rides the slice cadence — the EASC is fed on the same tick the
Classic uses for its scanline sample readout, which keeps one audio path in the
front end for both machines. The VBL is raised through the DAFB's swatch
interrupt rather than a VIA line, and the System's cursor task rides the DAFB's
**cursor-scanline** interrupt, not the VBL: the desktop enables the cursor
swatch alone, so the interrupt model has to gate each line on which swatch bits
are actually enabled or the pointer never moves.

## Where the machine helps the guest

Three places do work in C++ that hardware would have done in the guest, each for
a reason documented on its own page:

- **`.Sony` Prime** is served by the machine ([[Floppy SWIM2]]) rather than
  running the ROM's MFM engine against a bit-level SWIM2 model.
- **The on-disk SCSI driver's Prime** is served by the machine
  ([[SCSI Hard Disk]]) because the ROM's old-API SCSI Manager routes our
  driver's data phase into its discard drain.
- **The `.AppleCD` driver is installed by the machine**, because the System
  ships no CD driver at all and no disc can reach the drive queue without one.

In each case the guest keeps its own driver, DCE and completion path; only the
transfer itself is short-circuited, and everything returns through the guest's
`jIODone` exactly as the hardware path would have.

## 24-bit and 32-bit addressing

The '040 has no 24-bit mode in silicon — Apple synthesises one in the MMU page
tables, folding every high address bit away so a 24-bit-era pointer lands in the
low 16 MB. With **32-bit addressing** switched on in the Memory control panel
the folding stops, the ROM maps `$80000000`–`$FFFFFFFF` transparently
(`DTT1 = $807FC040`), and the full fitted RAM becomes usable.

That difference is unforgiving of anything that hides meaning in the high byte
of a pointer, and it caught this project once: the hand-assembled disk driver
faked a *locked Handle* by ORing `$80000000` into the master pointer it stored
in the unit table — which is exactly where the 24-bit Memory Manager keeps that
lock. Folding hid it through every boot ever measured. In 32-bit mode the ROM's
first `IODone` fetched the pointer back, addressed `$8000DDE4`, and the machine
stopped with a boot failure before a block of the System had been read. A
32-bit master pointer carries no flag bits at all, and nothing consults this one
in 24-bit mode either, so it now goes in clean. See [[Clean-Room Receipts]].

## Related

[[Architecture]] · [[Boot Process]] · [[Debugging and Tooling]]
