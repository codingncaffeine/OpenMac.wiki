# Architecture

OpenMac's core is a single dependency-free C++20 static library modeling a Macintosh Classic: a 68000 interpreter driving a small set of peer devices (VIA, real-time clock, ADB, NCR 5380 SCSI) that are all owned directly by a `Machine` object and wired together the way the real logic board wires them. This page covers each subsystem and the memory map that ties them together. For the boot-time behavior of these pieces working together, see [[Boot Process]]; for the SCSI controller specifically, see [[SCSI Hard Disk]].

## The 68000 Core

The CPU is a straight interpreter — no JIT — running a Motorola 68000 at its real 7.8336 MHz clock, driven by a build-time-generated dispatch table covering the full opcode map. Before any hardware was wired to it, the interpreter was validated against the SingleStepTests 680x0 conformance suite (per-instruction state and cycle traces against a known-correct reference): **100% state accuracy, 99% cycle accuracy**, with the residual documented as address-error exception pre-fault timing edge cases.

A-line (`1010`) instructions are the Toolbox trap dispatch mechanism the entire OS ABI rests on — every Memory Manager call, every Device Manager call, every Toolbox routine the ROM and applications use is one of these — so correct exception-frame behavior around them was treated as a first-class concern from the start rather than something to patch in once the OS appeared to boot.

## Memory Map

Address decoding is a straightforward set of range checks, matching the Classic's actual bus layout:

| Range | Contents |
|---|---|
| `$000000`–`$3FFFFF` | RAM (or a read-only ROM mirror while the boot overlay is active — see below) |
| `$400000`–`$57FFFF` | ROM, mirrored to fill the window |
| `$580000`–`$5FFFFF` | NCR 5380 SCSI controller (register = `(addr >> 4) & 7`) |
| `$600000`–`$7FFFFF` | RAM alias while the overlay is active; otherwise an unmapped hole |
| `$800000`–`$BFFFFF` | Zilog Z8530 SCC (serial) |
| `$C00000`–`$DFFFFF` | IWM (floppy controller) |
| `$E00000`–`$EFFFFF` | VIA 6522 |
| `$F00000`–`$FFFFFF` | unmapped |

The Z8530 SCC only needs a safe stub at this stage of the project — it reports "transmit buffer empty" / "all sent" on its control reads and otherwise stays out of the way, since nothing in the boot path or Finder desktop actually needs working serial I/O yet.

## The Boot Overlay

At reset, the 68000 needs its reset vectors from address 0 — normally RAM, which powers up with undefined contents. Real hardware handles this with a boot overlay: a latch that, while set, mirrors the ROM read-only across the low address space (writes still reach real RAM underneath).

The detail that matters for correctness is that the latch is **one-way**. It is set by power-on reset, cleared the first time the ROM itself drives VIA port A bit 4 low — and once cleared, nothing sets it again: not a later, unrelated write that happens to drive the same pin high, and not the 68000 `RESET` instruction (which resets peripherals but does not relatch the overlay). An early model that treated the overlay as "mirrors whatever the pin currently reads" corrupted low memory the moment the ROM reused that pin for something else, producing bad jumps that took real effort to trace back to the overlay logic. Modeling it as a proper one-way latch was the fix.

## VIA 6522

A single VIA services the machine's timers, its general interrupt routing, and — via its shift register — the entire ADB bus. Notable behavior confirmed against the ROM and cross-checked against public documentation:

- `/VBL` (vertical blanking) arrives on CA1, pulsed once per frame.
- CA2 receives a one-second pulse from the real-time clock's tick.
- Shift-register completion raises **both** the SR interrupt flag and CB1 — a real-hardware quirk that a naive single-flag model misses.

## Real-Time Clock / PRAM

The RTC is modeled as two separate things: the serial wire protocol (clock/data/enable line handshaking) and the actual time value plus 256-byte PRAM contents. Only the protocol state resets on a 68000 `RESET` instruction; the time and PRAM survive it, matching real battery-backed hardware.

## ADB (Apple Desktop Bus)

ADB is a single shared serial line multiplexing the keyboard, the mouse, and (potentially) other input devices, driven bit-by-bit through the VIA's shift register under firmware control. The transceiver model covers:

- The 2-bit transaction state (command / even data byte / odd data byte / idle), read off VIA port B bits 4–5.
- The `/INT` service-request line (VIA port B bit 3). It must stay **high through an entire data transfer** — pulling it low mid-response is read by the ROM's ADB manager as an unsolicited device event and derails the transaction. This was one of two root-cause bugs behind an early mouse/keyboard-during-boot wedge (the other was a state-machine gating bug — see below); together they're documented as the project's ADB boot-fix reference.
- Shift-register completion raising both the SR interrupt and CB1, matching the VIA behavior above.
- **Service requests (SRQ):** a device with pending data pulls the bus during another device's stop bit, prompting the ROM to poll all devices instead of just the one it last talked to. Getting the ROM to keep polling the keyboard *as well as* the mouse required extending this mechanism explicitly to the mouse — a pending mouse report now interrupts the keyboard's poll turn instead of the mouse going silently unheard.
- A **once-per-frame idle wake**, mirroring the roughly 60 Hz cadence a real ADB manager polls at: when the bus is idle and a device has data pending, the model re-stages that device's last Talk response and fires a shift completion to nudge the ROM's ADB manager back into its poll round-robin — necessary because the ROM stops actively driving the bus once nothing has answered for a while, and a bare interrupt pulse with no re-staged data reads as a bus error/reset rather than a real report.

A second, subtler bug lived in the state machine rather than the wire protocol: after the idle wake above, the ROM sets its "read pending data" state without re-issuing a command, so a model that only clocked a shift while a command transaction was formally open stalled forever waiting for a command that was never coming. The fix was to clock any non-idle state whenever the VIA has armed the shift register, regardless of whether a transaction is formally "open" — matching how a real ADB manager services those states unconditionally.

## Video

A 512×342, 1-bit-per-pixel monochrome framebuffer lives directly in main RAM (there is no separate framebuffer chip) at a fixed offset from the top of RAM, toggled between a main and an alternate buffer by a VIA port A bit. The display refreshes at roughly 60.15 Hz, with `/VBL` delivered as a VIA CA1 transition once per frame.

## Sound

Sound is PWM-style: one 8-bit sample per scanline, read from a small buffer near the top of RAM (following the video buffer's same main/alternate toggle), scaled by a 3-bit volume field on VIA port A and gated by a VIA port B bit. OpenMac samples this buffer directly at the line rate (roughly 22.25 kHz) rather than modeling a separate sound chip — so the startup chime and system beeps are the ROM's own generated waveform, not a bundled recording.

## IWM + the .Sony High-Level Driver Replacement

Rather than emulating the IWM controller's GCR bit-stream encoding and physical head-stepping state machine — the level of detail a fully hardware-accurate floppy implementation would need — OpenMac intercepts the ROM's own `.Sony` disk driver at its Open, Prime, Control, and Status entry points and services a raw disk image directly. A minimal IWM model still sits underneath for the handful of status lines the ROM checks before it will even attempt to open the driver (disk-in-place, write-protect, and a mode-register readback its own warm-up loop insists on seeing echoed correctly). Full detail, including how the driver is located inside the ROM and why this approach also permits floppy images larger than the physical original, is in [[Boot Process]].

## SCSI

The NCR 5380 SCSI controller is a from-scratch, register-accurate model living alongside the VIA, RTC, and ADB as a peer device owned by `Machine`. It is the newest and most involved subsystem in the project — full detail, including the bus protocol, the Apple disk layout, and the hand-assembled 68k disk driver that runs on top of it, is on its own page: [[SCSI Hard Disk]].
