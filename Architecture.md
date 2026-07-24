# Architecture

OpenMac's core is a single dependency-free C++20 static library modeling a Macintosh Classic: a 68000 interpreter driving a small set of peer devices — VIA, real-time clock, ADB, NCR 5380 SCSI — all owned directly by a `Machine` object and wired together the way the real logic board wires them.

This page is a short index. Each hardware unit has its own page with the actual clean-room receipts — register maps, base addresses, bit layouts, ROM addresses, and the specific reverse-engineered behaviors behind it. Start with whichever subsystem you're investigating:

| Unit | Covers |
|---|---|
| [[CPU 68000]] | The interpreter, its 64K dispatch table, the register file, and the exception/interrupt machinery — including the full group-0 (address error) stack frame layout. SingleStepTests conformance: 100% state, ~99% cycles. |
| [[Memory Map and Overlay]] | The full address decode table and the one-way boot-overlay latch that makes the reset vectors readable at power-on. |
| [[VIA 6522]] | The register map, T1/T2 timers, and the Mac-specific port wiring (VBL, RTC lines, ADB state, screen/sound buffer select). |
| [[RTC and PRAM]] | The bit-banged serial protocol, command byte format, the extended (XPRAM) addressing scheme, and the one-second interrupt. |
| [[ADB]] | The transceiver protocol, Talk/Listen formats, service requests, and the two boot-time wedge bugs (and fixes) that took the most reverse-engineering to nail down. |
| [[Disk IWM and Sony]] | The high-level `.Sony` driver interception that replaces IWM bit-level emulation, the minimal IWM sense-line model underneath it, and why it supports larger-than-original floppy images. |
| [[Video]] | The 512×342 1bpp framebuffer, the main/alternate buffer toggle, and VBL timing. |
| [[Sound]] | The per-scanline PWM sample readout and why the startup chime is the ROM's own generated waveform. |
| [[SCC Serial]] | The minimal Z8530 stub — just enough for the ROM's boot-time presence checks. |

The newest and most involved subsystem, the NCR 5380 SCSI controller and everything built on top of it, has its own dedicated deep-dive rather than living in this index: see [[SCSI Hard Disk]].

## The Frame Loop

The pages above describe each device in isolation; this is how they interleave in time. `Machine::runFrame` advances the machine by exactly one 60.15 Hz video frame, and every other cadence is derived from the CPU's own cycle count as it runs — there is no separate scheduler thread:

- **Per instruction** — `stepInstruction` latches the pending interrupt level from the VIA (`setIrqLevel(via.irqAsserted() ? 1 : 0)`), executes one 68000 instruction, then calls `tickDevices` with that instruction's cycle count. `tickDevices` advances device time from the same clock: the [[VIA 6522]] ticks once per 10 CPU cycles (783.36 kHz), and a one-second accumulator fires the [[RTC and PRAM]] tick (and pulses CA2) every 7,833,600 cycles.
- **Per scanline** — the frame is 370 lines of 352 cycles. After running each line's worth of instructions, one [[Sound]] sample is read from the PWM buffer. `/VBL` ([[VIA 6522]] CA1) is driven high at line 0 and pulsed low at line 342, so the vertical-blank interrupt fires for the visible 342 lines out of every 370.
- **Per frame** — at the VBL point, a single [[ADB]] idle-wake nudge keeps the ROM's autopoll cycling (with the back-off described on the ADB page), and — once the System is up — a guarded `_MountVol` pump attaches a pending [[SCSI Hard Disk]] volume.

In short: CPU cycles are the master clock, the VIA divides them down to its own tick and the one-second RTC pulse, scanlines pace sound and the VBL, and the frame boundary is where VBL and the once-per-frame housekeeping happen.

For the reverse-engineering discipline behind all of the above, see [[Clean-Room Methodology]] and its [[Clean-Room Receipts]] ledger. For how it was all diagnosed and verified, see [[Debugging and Tooling]].
