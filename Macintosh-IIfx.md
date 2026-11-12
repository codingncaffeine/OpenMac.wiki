# Macintosh IIfx

The Macintosh IIfx (1990) is OpenMac's third machine and its most involved
logic board: a 40 MHz 68030/68882 behind Apple's FMC memory controller, an
OSS interrupt controller, two I/O Processors that own the serial ports and
the floppy/ADB side, an NCR 5380 with the IIfx's own DMA channel, the
original Apple Sound Chip, and six NuBus slots — of which slot `$9` holds the
[[Display Card 8-24 GC]], the accelerated video card whose Am29000 draws the
desktop. It is a separate `IifxMachine` object beside the Classic's `Machine`
and the [[Quadra 650]]'s `QuadraMachine`, sharing the file-system, disk-image
and front-end layers, the VIA and clock chip models, and nothing else.

It boots the 512 KB IIfx ROM (checksum `4147DD77`) and System 6/7 media to the
Finder from floppy or SCSI in every legal RAM layout, and — with Apple's 8•24
GC software installed — to the card's accelerated desktop in 1-bit through
24-bit color, in both 24-bit and 32-bit addressing.

To set that up — which card ROM, which software, and where each one goes —
see [Setting it up: getting the rocket](Display-Card-8-24-GC#setting-it-up-getting-the-rocket).

## What the machine is made of

| Part | Model | Page |
|---|---|---|
| CPU | 68030 @ 40 MHz with 68882 (the '030 side of the shared 680x0 interpreter: MMU with the 22-entry ATC and table walker, transparent translation, data cache) | [[CPU 68040]] (the shared '020/'030/'040 core) |
| Memory controller | FMC — RAM in four-SIMM banks, the ROM alias, and its cache, which fills only on burst reads, wraps, retries, and snoops writes | this page |
| Interrupt controller | OSS — sixteen sources with ROM-programmed priorities, the 60 Hz clock, power-off | this page |
| I/O Processors | Two 65C02-class IOPs running Apple's downloaded firmware: the **SCC IOP** in front of the Z8530, and the **ISM IOP** owning the SWIM floppy controller and ADB | this page, [[SCC Serial]], [[ADB]] |
| SCSI | NCR 5380 plus the IIfx SCSI DMA channel | [[SCSI Hard Disk]] |
| Floppy | Internal SuperDrive behind the SWIM, served through the ISM IOP | this page |
| Sound | Apple Sound Chip (the original ASC, not the Quadra's EASC): four wavetable voices, FIFOs, the startup chime | [[Apple Sound Chip]] |
| Video | Slot `$9`: the Display Card 8•24 GC when its declaration ROM is supplied, otherwise a documented Macintosh II-class frame-buffer card | [[Display Card 8-24 GC]], [[CPU Am29000]] |
| Timers, clock, PRAM | VIA1 (a real 6522) and the 343-0042 clock/PRAM chip on VIA PB0–2 | [[VIA 6522]], [[RTC and PRAM]] |

## Address map

| Range | Contents |
|---|---|
| `$00000000`–`$07FFFFFF` | RAM. Legal totals are the four-SIMM bank sums 4, 8, 16, 20, 32, 64, 68, 80 and 128 MB; the ROM is overlaid at `$00000000` at power-on and the first native-ROM access drops the overlay (and flushes the FMC cache tags that referred to it) |
| `$40000000`–`$4FFFFFFF` | ROM, `$40800000` its natural home, mirrored |
| `$50000000`–`$53FFFFFF` | The I/O window, mirrored every `$40000`; sub-decoded in 8 KiB blocks (below) |
| `$F9000000`–`$F9FFFFFF` | Slot `$9` standard space (24-bit tag bits ignored, per Apple's card design guide) |
| `$90000000`–`$9FFFFFFF` | Slot `$9` super space — the 8•24 GC's frame buffer aperture at `+$0C000000`, its shared control window in the low 64 KiB, its expansion DRAM at `+$0D000000` |
| everything else | bus error — the ROM's own sizing probes depend on a failed cycle |

### The I/O window

| Offset (`$50000000 +`) | Device |
|---|---|
| `$00000` | VIA1 (registers every `$200`) |
| `$02000` | RTC data line (a diagnostic select; software reaches the clock through VIA PB0–2) |
| `$04000` | SCC IOP |
| `$06000` | Z8530 directly — only while the SCC IOP is bypassed; otherwise a bus error |
| `$08000`, `$0C000` | SCSI DMA channel (control, count, address, watchdog, FIFO) |
| `$0E000` | NCR 5380 (registers every `$10`) |
| `$10000` | ASC |
| `$12000` | ISM IOP |
| `$16000` | *No direct ADB port* — the ISM IOP owns ADB, and third-party probes must fail with a bus error, which they do |
| `$18000` | BIU30 |
| `$1A000` | OSS |
| `$1C000`–`$20000` | OSS expansion selects: decoded and terminated, but nothing drives the bus, so they read `$FF` and swallow writes. The ROM writes a walking pattern here and would treat readback as installed hardware (the RAM Parity Unit), so these must not be backed by storage |
| `$0A000`, `$14000`, `$22000` and up | outside the OSS's DSACK bracket: bus error |

## Interrupts

The OSS gathers sixteen sources — the six slots, sound, SCSI, the 60 Hz clock,
VIA1 — and the ROM programs each source's priority in the OSS registers; the
CPU's interrupt level is the highest priority among the pending sources.
Level inputs stay pending while asserted; the 60 Hz clock is a latched
edge. The card interrupts through slot `$9`.

## The frame loop

`IifxMachine::runFrame` advances one 60.15 Hz frame — 665,004 cycles at
40 MHz — with every cadence derived from the CPU's cycle count:

- **Per instruction** — execute one 68030 instruction, then advance every
  device by its cycle count: the SCSI DMA channel; the video card (the
  [[CPU Am29000]] runs its slots at an exact 3:4 ratio to the 68030, so the
  card sees 30 MHz); the [[VIA 6522]] at 783.36 kHz; the SWIM surface and
  floppy track; both IOPs' 65C02 firmware; the SCC and its DMA requests; and
  the [[Apple Sound Chip]] sample clock. The interrupt level is recomputed
  from the OSS afterwards.
- **Per second** — the [[RTC and PRAM]] tick.
- **Per frame** — the OSS's 60 Hz clock pulse (and, on the synthetic video
  card only, its VBL — the 8•24 GC generates its own from its raster timing).

## Status and known limits

- The private boot matrix (System 7.1 SCSI 80/160 MB and floppy-installer
  boots across all nine RAM sizes) and the public matrix are green, on both
  MSVC and gcc.
- The 8•24 GC desktop is verified headless — see that page's list — and is
  **not yet real-time**: with the card busy the machine runs about three
  quarters of real time on the current host. Where the time goes (the card's
  interpreter, the 68030's memory path, per-instruction device ticks) is
  measured and being worked; the fixes so far are bit-exact.
- Storage: the boot disk on SCSI ID 0 and a second seat on ID 1 (drive 5)
  for a transfer disk, a second disk image or a host folder served as a
  volume — the same seat the Classic and the Quadra have. Both disks carry
  their own driver partition, so the ROM's startup scan loads both drivers;
  a volume put on the second seat while the machine is running therefore
  mounts on the next restart, and the front end keeps it across that restart.
- Cycle accuracy is not claimed for the card (see [[CPU Am29000]]) or for the
  IOPs' 65C02 cores, which are stepped per instruction.

For how the machine was brought up and instrumented, see
[[Debugging and Tooling]]; for the card's story, [[Display Card 8-24 GC]].
