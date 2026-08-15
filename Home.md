# OpenMac

**OpenMac** is a from-scratch, clean-room Macintosh emulator: a dependency-free C++20 core with a themeable .NET WPF desktop shell on top. It now models **three machines** — a **Macintosh Classic** (68000), a **Macintosh IIfx** (68030, with the accelerated **Display Card 8•24 GC** whose Am29000 draws the desktop) and a **Quadra 650** (68040) — sharing one core, one front end, and one set of disk, file-system and tooling layers.

Every subsystem was implemented directly from Motorola/Apple/NCR/Zilog/Rockwell/AMD technical documentation and from observing the real Macintosh ROM's own behavior, never by reading another emulator's source — with one credited exception, the Am29000 instruction core adapted from MAME under its BSD license (see [[CPU Am29000]]). See [[Clean-Room Methodology]] for what that means in practice, and [[Clean-Room Receipts]] for the fact-by-fact provenance ledger.

## The three machines

| | Macintosh Classic | Macintosh IIfx | Quadra 650 |
|---|---|---|---|
| CPU | 68000 @ 7.8336 MHz | 68030 @ 40 MHz with 68882 | 68040 @ 33.33 MHz, with FPU and MMU |
| RAM | 1–4 MB | 4–128 MB in four-SIMM bank totals, 24- or 32-bit addressing | 8–136 MB, 24- or 32-bit addressing |
| Video | 512×342, 1bpp, on-board | [[Display Card 8-24 GC]] — Am29000-accelerated, 640×480, 1 bpp to 24-bit direct color | [[Video DAFB]] — six sizes, 512×384 to 1152×870, up to 8bpp |
| Storage | NCR 5380 SCSI, IWM floppy | NCR 5380 with the IIfx DMA channel, SWIM SuperDrive behind an I/O Processor | [[SCSI 53C96]], [[Floppy SWIM2]] |
| Sound | Per-scanline PWM buffer | [[Apple Sound Chip]] (original ASC) | [[Apple Sound Chip]] (EASC), two FIFOs |
| Serial | Z8530 presence stub | Z8530 behind the SCC I/O Processor | Modeled Z8530 — see [[SCC Serial]] |
| Boots | System 6.0.8, 7.0.1, and the ROM's built-in 6.0.3 ROM disk | System 7.1 from floppy or SCSI, to the card's accelerated desktop | System 7.5 and 7.5.3 from a hard disk |

The Classic is documented across the per-unit hardware pages; the IIfx and the Quadra have their own machine pages, [[Macintosh IIfx]] and [[Quadra 650]], plus pages for the parts that are genuinely different silicon.

## Current status

- **All three machines boot to a working Finder desktop.** The Classic from floppy, from a SCSI hard disk, and from the ROM disk; the IIfx from floppy or SCSI in every legal RAM layout; the Quadra from a SCSI hard disk running System 7.5 or 7.5.3, and through the full seven-floppy 7.5 installer.
- **The IIfx's desktop is drawn by a real graphics accelerator.** With Apple's 8•24 GC software installed, the card's Am29000 runs Apple's GC QuickDraw unmodified — startup rocket, Finder, window drags, live depth switching from Black & White to Millions of colors — in both 24-bit and 32-bit addressing. See [[Display Card 8-24 GC]] for the card and the story of its bring-up, and [[CPU Am29000]] for the two processor-core facts that turned it on.
- **Mouse and keyboard work on all three** — one ADB transceiver model serves the Classic and the Quadra, including the service-request behavior the ROM's autopoll depends on; the IIfx's ADB lives behind its I/O Processor firmware.
- **Sound plays on all three** — the Classic's scanline PWM buffer, the IIfx's ASC, and the Quadra's EASC including the ROM's compressed startup chime, decoded rather than sampled.
- **Real HFS volumes mount over an emulated SCSI bus** on every machine, reads and writes genuinely traversing the bus, writes persisted back to the host image. See [[SCSI Hard Disk]].
- **Removable media**: floppy images (400K/800K/1.44 MB, DiskCopy 4.2 and MacBinary containers, written back to their files), CD-ROM disc images, and a host folder kept mounted as a live volume.
- **Parameter RAM persists between sessions** — see [[RTC and PRAM]].
- The 68000 core is validated against the SingleStepTests 680x0 conformance suite: 100% state accuracy, ~99% cycle accuracy.

## Wiki pages

- [[Architecture]] — index to the hardware reference, and how the frame loop interleaves devices on each machine
- [[Macintosh IIfx]] — the third machine: FMC, OSS, the two I/O Processors, the I/O window, and the frame loop
- [[Display Card 8-24 GC]] — the accelerated video card: memories, RAMDAC, the host↔card protocol, and how it was brought up
- [[CPU Am29000]] — the card's processor: provenance, and the manual-backed semantics that had to be right
- [[Quadra 650]] — the second machine: address map, I/O window, interrupt priorities, and what is different from the Classic
- [[Clean-Room Methodology]] — how everything here was reverse-engineered from public documentation and the ROM's own behavior
- [[Clean-Room Receipts]] — the provenance ledger: every load-bearing fact, its source tier, and how it was verified
- [[SCSI Hard Disk]] — the disk stack: partition map, the hand-built 68k driver, and the ROM disassembly behind it
- [[Boot Process]] — overlay, RAM test, boot-device selection, and each machine's path to a desktop
- [[Debugging and Tooling]] — the headless trace tools and instruments that drove every bring-up here
