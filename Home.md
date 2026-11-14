# OpenMac

**OpenMac** is a from-scratch, clean-room Macintosh emulator: a dependency-free C++20 core with a themeable .NET WPF desktop shell on top. It now models **five machines** — a **Macintosh Classic** (68000), a **Macintosh SE/30** (68030), a **Macintosh IIfx** (68030, with the accelerated **Display Card 8•24 GC** whose Am29000 draws the desktop), a **Quadra 650** and a **Quadra 950** (both 68040) — sharing one core, one front end, and one set of disk, file-system and tooling layers.

Every subsystem was implemented directly from Motorola/Apple/NCR/Zilog/Rockwell/AMD technical documentation and from observing the real Macintosh ROM's own behavior, never by reading another emulator's source — with one credited exception, the Am29000 instruction core adapted from MAME under its BSD license (see [[CPU Am29000]]). See [[Clean-Room Methodology]] for what that means in practice, and [[Clean-Room Receipts]] for the fact-by-fact provenance ledger.

## The five machines

| | Macintosh Classic | Macintosh SE/30 | Macintosh IIfx | Quadra 650 | Quadra 950 |
|---|---|---|---|---|---|
| CPU | 68000 @ 7.8336 MHz | 68030 @ 15.6672 MHz with 68882 | 68030 @ 40 MHz with 68882 | 68040 @ 33.33 MHz, with FPU and MMU | 68040 @ 33.33 MHz, with FPU and MMU |
| RAM | 1–4 MB | 1–128 MB in two banks; more than 8 MB in use with the 32-Bit System Enabler | 4–128 MB in four-SIMM bank totals, 24- or 32-bit addressing | 8–136 MB, 24- or 32-bit addressing | 8–256 MB in four banks |
| Video | 512×342, 1bpp, on-board | 512×342, 1bpp, on-board behind a video ROM (the original file or OpenMac's own) | [[Display Card 8-24 GC]] — Am29000-accelerated, 640×480, 1 bpp to 24-bit direct color | [[Video DAFB]] — six sizes, 512×384 to 1152×870, up to 8bpp | [[Video DAFB]], stand-alone chip — the same six sizes, 1 or 2 MB of video RAM, up to 32-bit color |
| Storage | NCR 5380 SCSI, IWM floppy | NCR 5380 SCSI, SWIM SuperDrive worked by the ROM's own driver | NCR 5380 with the IIfx DMA channel, SWIM SuperDrive behind an I/O Processor | [[SCSI 53C96]], [[Floppy SWIM2]] | two [[SCSI 53C96]] buses, SWIM SuperDrive behind an I/O Processor |
| Sound | Per-scanline PWM buffer | [[Apple Sound Chip]] (original ASC), speaker mix and stereo jack | [[Apple Sound Chip]] (original ASC) | [[Apple Sound Chip]] (EASC), two FIFOs | [[Apple Sound Chip]] (EASC) |
| Serial | Z8530 presence stub | Modeled Z8530 — see [[SCC Serial]] | Z8530 behind the SCC I/O Processor | Modeled Z8530 — see [[SCC Serial]] | Z8530 behind the SCC I/O Processor |
| Boots | System 6.0.8, 7.0.1, and the ROM's built-in 6.0.3 ROM disk | System 6.0.8, 7.0.1, 7.1 and 7.5 from a floppy or a hard disk | System 7.1 from floppy or SCSI, to the card's accelerated desktop | System 7.5 and 7.5.3 from a hard disk | System 7.5 and Mac OS 8.1 from a hard disk or a CD |

The Classic is documented across the per-unit hardware pages; the SE/30, the IIfx and the two Quadras have their own machine pages, [[Macintosh SE30]], [[Macintosh IIfx]], [[Quadra 650]] and [[Quadra 950]], plus pages for the parts that are genuinely different silicon.

## Current status

- **All five machines boot to a working Finder desktop.** The Classic from floppy, from a SCSI hard disk, and from the ROM disk; the SE/30 from a floppy or a hard disk running System 6.0.8, 7.0.1, 7.1 or 7.5, with thirteen RAM sizes from 1 to 128 MB; the IIfx from floppy or SCSI in every legal RAM layout; the Quadra 650 from a SCSI hard disk running System 7.5 or 7.5.3, and through the full seven-floppy 7.5 installer; the Quadra 950 from a hard disk or a CD running System 7.5 or Mac OS 8.1.
- **The IIfx's desktop is drawn by a real graphics accelerator.** With Apple's 8•24 GC software installed, the card's Am29000 runs Apple's GC QuickDraw unmodified — startup rocket, Finder, window drags, live depth switching from Black & White to Millions of colors — in both 24-bit and 32-bit addressing. See [[Display Card 8-24 GC]] for the card and the story of its bring-up, and [[CPU Am29000]] for the two processor-core facts that turned it on.
- **Mouse and keyboard work on all five** — one ADB transceiver model serves the Classic, the SE/30 and the Quadra 650, including the service-request behavior the ROM's autopoll depends on; the ADB of the IIfx and the Quadra 950 lives behind I/O Processor firmware.
- **Sound plays on all five** — the Classic's scanline PWM buffer, the SE/30's and the IIfx's ASC, and the Quadras' EASC including the ROM's compressed startup chime, decoded rather than sampled.
- **Real HFS volumes mount over an emulated SCSI bus** on every machine, reads and writes genuinely traversing the bus, writes persisted back to the host image. See [[SCSI Hard Disk]].
- **Removable media**: floppy images (400K/800K/1.44 MB, DiskCopy 4.2 and MacBinary containers, written back to their files), CD-ROM disc images, and a host folder kept mounted as a live volume.
- **Parameter RAM persists between sessions** — see [[RTC and PRAM]].
- The 68000 core is validated against the SingleStepTests 680x0 conformance suite: 100% state accuracy, ~99% cycle accuracy.

## Wiki pages

- [[Architecture]] — index to the hardware reference, and how the frame loop interleaves devices on each machine
- [[Macintosh SE30]] — the fifth machine, the Macintosh SE/30: how the ROM tells it from its three relatives, the bank decode, the screen and its video ROM, bus cycles at their real length, and what System 7.5 does to its Apple menu, each fact with its source
- [[Macintosh IIfx]] — the third machine: FMC, OSS, the two I/O Processors, the I/O window, and the frame loop
- [[Display Card 8-24 GC]] — the accelerated video card: memories, RAMDAC, the host↔card protocol, and how it was brought up
- [[CPU Am29000]] — the card's processor: provenance, and the manual-backed semantics that had to be right
- [[Quadra 650]] — the second machine: address map, I/O window, interrupt priorities, and what is different from the Classic
- [[Quadra 950]] — the fourth machine: memory controller, the clock, parameter RAM and power microcontroller, two I/O Processors, two SCSI buses, and its video chip, each fact with its source
- [[Clean-Room Methodology]] — how everything here was reverse-engineered from public documentation and the ROM's own behavior
- [[Clean-Room Receipts]] — the provenance ledger: every load-bearing fact, its source tier, and how it was verified
- [[SCSI Hard Disk]] — the disk stack: partition map, the hand-built 68k driver, and the ROM disassembly behind it
- [[Boot Process]] — overlay, RAM test, boot-device selection, and each machine's path to a desktop
- [[Debugging and Tooling]] — the headless trace tools and instruments that drove every bring-up here
