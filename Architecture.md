# Architecture

OpenMac's core is a single dependency-free C++20 static library holding **two
machines**. Each is a CPU interpreter driving a set of peer devices, all owned
directly by a machine object and wired the way that logic board wires them:

- `Machine` — a **Macintosh Classic**: a [[CPU 68000]] with a VIA, the
  real-time clock, ADB, and an NCR 5380 SCSI controller.
- `QuadraMachine` — a **[[Quadra 650]]**: a [[CPU 68040]] with two VIAs, DAFB
  video, a 53C96, a SWIM2, a Z8530 and the EASC sound chip.

They share the file-system and disk-image layers, the front end, and exactly two
chip models — the VIA 6522 and the 343-0042 clock/PRAM part, which really are
the same silicon in both machines.

This page is a short index. Each hardware unit has its own page with the actual
clean-room receipts — register maps, base addresses, bit layouts, ROM addresses,
and the specific reverse-engineered behaviors behind them.

## Shared

| Unit | Covers |
|---|---|
| [[VIA 6522]] | The register map, T1/T2 timers, and the Mac-specific port wiring (VBL, RTC lines, ADB state, screen/sound buffer select). |
| [[RTC and PRAM]] | The bit-banged serial protocol, command byte format, the extended (XPRAM) addressing scheme, the one-second interrupt, and how parameter RAM now survives being switched off. |
| [[ADB]] | The transceiver protocol, Talk/Listen formats, service requests, and the two boot-time wedge bugs (and fixes) that took the most reverse-engineering to nail down. |
| [[SCC Serial]] | The Classic's minimal stub, and the Quadra's modeled Z8530 — including the echoed status register that stalled System 7.5 for a whole session. |

## Macintosh Classic

| Unit | Covers |
|---|---|
| [[CPU 68000]] | The interpreter, its 64K dispatch table, the register file, and the exception/interrupt machinery — including the full group-0 (address error) stack frame layout. SingleStepTests conformance: 100% state, ~99% cycles. |
| [[Memory Map and Overlay]] | The full address decode table and the one-way boot-overlay latch that makes the reset vectors readable at power-on. |
| [[Disk IWM and Sony]] | The high-level `.Sony` driver interception that replaces IWM bit-level emulation, the minimal IWM sense-line model underneath it, and why it supports larger-than-original floppy images. |
| [[Video]] | The 512×342 1bpp framebuffer, the main/alternate buffer toggle, and VBL timing. |
| [[Sound]] | The per-scanline PWM sample readout and why the startup chime is the ROM's own generated waveform. |

## Quadra 650

| Unit | Covers |
|---|---|
| [[Quadra 650]] | The machine itself: address map, the IOSB I/O window's sub-decodes, interrupt priorities, the frame loop, and 24- versus 32-bit addressing. |
| [[CPU 68040]] | The second interpreter: the '020-era additions, `MOVE16`/`CINV`/`CPUSH`, restart-safe fault semantics, the MMU (transparent translation, table walk, software ATC), and the FPU — with the four defects that each produced a visible failure. |
| [[Video DAFB]] | The register file, the six displays and how a monitor identifies itself through sense lines, the CLUT's three-phase write, and the cursor-scanline interrupt the System's pointer actually rides. |
| [[SCSI 53C96]] | The sequencer, multi-target bus, and the pseudo-DMA port whose bus error *is* the not-ready handshake. |
| [[Floppy SWIM2]] | Serving `.Sony` Prime through both address faces, container peel-and-reassemble write-back, and the eject ordering that decides whether a volume comes back. |
| [[Apple Sound Chip]] | The two FIFOs, the interrupt enables that live at the registers nothing writes, level-not-edge interrupt semantics, and the CD-XA ADPCM startup chime. |

The disk stack built on top of both SCSI controllers has its own deep-dive
rather than living in this index: see [[SCSI Hard Disk]].

## The frame loops

The pages above describe each device in isolation; this is how they interleave
in time. Neither machine has a scheduler thread — every cadence is derived from
the CPU's own cycle count as it runs.

### Classic

`Machine::runFrame` advances one 60.15 Hz video frame.

- **Per instruction** — latch the pending interrupt level from the VIA, execute
  one instruction, then advance device time by that instruction's cycle count.
  The [[VIA 6522]] ticks once per 10 CPU cycles (783.36 kHz), and a one-second
  accumulator fires the [[RTC and PRAM]] tick (and pulses CA2) every 7,833,600
  cycles.
- **Per scanline** — the frame is 370 lines of 352 cycles; one [[Sound]] sample
  is read from the PWM buffer per line. `/VBL` is driven high at line 0 and
  pulsed low at line 342, so the vertical-blank interrupt fires for the visible
  342 lines of every 370.
- **Per frame** — one [[ADB]] idle-wake nudge keeps the ROM's autopoll cycling,
  and, once the System is up, a guarded mount pump attaches a pending
  [[SCSI Hard Disk]] volume.

### Quadra

`QuadraMachine::runFrame` advances the same 60.15 Hz frame as **370 slices of
1498 cycles** at 33.33 MHz.

- **Per slice** — the [[Apple Sound Chip]] is fed on the slice cadence, which
  deliberately matches the Classic's scanline sample readout so the front end
  has one audio path for both machines.
- **Interrupts** come from the devices themselves rather than a per-line
  raster count: the vertical blank and the cursor scanline are both
  [[Video DAFB]] swatch interrupts, and the priority order is SCC at level 4,
  VIA2 at 2, VIA1 at 1.
- **Per frame** — the same idle-wake and mount-pump housekeeping as the Classic,
  under the same rule: never inject into a running application, and gate on a
  live volume-control-block queue rather than a frame count.

For the reverse-engineering discipline behind all of the above, see
[[Clean-Room Methodology]] and its [[Clean-Room Receipts]] ledger. For how it
was diagnosed and verified, see [[Debugging and Tooling]].
