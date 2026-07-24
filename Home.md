# OpenMac

**OpenMac** is a from-scratch, clean-room emulator for the Macintosh Classic, built as a dependency-free C++20 core with a themeable .NET WPF desktop shell on top. Every subsystem — the 68000 interpreter, the VIA, the ADB bus, the video and sound hardware, the floppy driver replacement, and the SCSI hard disk stack — was implemented directly from Motorola/Apple/NCR/Rockwell technical documentation and from observing the real Macintosh ROM's own behavior, never by reading another emulator's source. See [[Clean-Room Methodology]] for what that means in practice and why it matters.

This wiki documents the architecture, the boot process, the clean-room hard disk stack, and the tooling that made all of it possible to reverse-engineer and verify.

## What This Is

OpenMac emulates the Macintosh Classic — a cost-reduced Macintosh SE, close enough to it that most SE-level hardware documentation applies without change: a 7.8336 MHz Motorola 68000, 512×342 1-bit-per-pixel video, a single VIA 6522 driving timers and the ADB input bus, a real-time clock/PRAM chip, and an NCR 5380 SCSI controller for hard disk storage. The core is a dependency-free static library; a Dear ImGui/SDL3 shell and a themeable .NET 11 WPF GUI both sit on top of it as thin front ends, and a libretro core is on the roadmap so OpenMac can eventually run inside a frontend such as Emutastic.

## Current Status

- **Boots System 6 to a working Finder desktop**, two independent ways: from a floppy disk image (System 6.0.8), and by forcing the Classic ROM's own built-in System 6.0.3 "ROM disk" via the documented Cmd-Opt-X-O startup combination. See [[Boot Process]].
- **Mouse and keyboard work at the desktop** — a full ADB transceiver model, including the service-request behavior needed to keep both the mouse and the keyboard alive under the ROM's autopoll.
- **Sound plays** — the startup chime and system sounds are produced by sampling the machine's own emulated PWM sound buffer, not a bundled recording.
- **A real HFS hard disk mounts over an emulated SCSI bus, on the first attempt — and reads and writes both genuinely traverse the bus, with writes persisted back to the host disk image.** A from-scratch NCR 5380 controller model, a hand-built Apple Partition Map, and a hand-assembled 68k disk driver work together so the ROM's own boot code discovers, validates, loads, and runs a disk driver exactly as it would on real hardware — no host-side shortcut standing in for the disk. See [[SCSI Hard Disk]], the project's current centerpiece.
- The 68000 core is validated against the SingleStepTests 680x0 conformance suite: 100% state accuracy, 99% cycle accuracy.

## Architecture At a Glance

| Subsystem | Status | Notes |
|---|---|---|
| 68000 interpreter | Working | Build-time-generated dispatch table, no JIT; conformance-tested |
| VIA 6522 | Working | Timers, interrupts, ADB shift register |
| ADB (mouse + keyboard) | Working | Transceiver protocol, autopoll, service requests |
| Real-time clock / PRAM | Working | Protocol state machine; time and PRAM survive reset |
| Video | Working | 512×342 1bpp framebuffer, VBL timing |
| Sound | Working | Per-scanline PWM sample readout |
| Floppy (.Sony replacement) | Working | High-level driver hook, not IWM bit-level emulation |
| ROM-disk boot (Cmd-Opt-X-O) | Working | Boots the ROM's built-in System 6.0.3 |
| SCSI hard disk (NCR 5380) | Working | Mounts, reads, and writes over the real bus, with writes persisted — see [[SCSI Hard Disk]] |
| libretro core | Planned | So OpenMac can run inside a frontend |

## Wiki Pages

- [[Architecture]] — index to the hardware reference: the 68000 core, memory map, VIA, RTC, ADB, floppy driver, video, sound, and serial, each with its own clean-room receipts page
- [[Clean-Room Methodology]] — how everything here was reverse-engineered from public documentation and the ROM's own behavior, and how that discipline was maintained
- [[Clean-Room Receipts]] — the provenance ledger: every load-bearing reverse-engineered fact, its source tier, and how it was verified, in one auditable table
- [[SCSI Hard Disk]] — the NCR 5380 model, the Apple Partition Map disk layout, the hand-built 68k driver, and the ROM disassembly that made it possible
- [[Boot Process]] — the boot overlay, the RAM test, boot-device selection, the floppy path, and the ROM-disk boot combination
- [[Debugging and Tooling]] — the headless trace tool and debugger primitives that drove every one of these bring-ups
