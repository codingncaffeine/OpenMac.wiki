# Quadra 950

The Quadra 950 is OpenMac's fourth machine: a 33 MHz 68040 tower with four RAM
banks, built-in video with up to 2 MB of video RAM, two SCSI buses, and two I/O
Processors in front of its floppy drive, keyboard, mouse and serial ports. It is
a `Quadra950Machine` next to the [[Quadra 650]]'s `QuadraMachine`. From the 650
it takes the [[CPU 68040]], the [[Video DAFB]] model (as a second variant), the
[[SCSI 53C96]] chip (twice), the [[Apple Sound Chip]], and the hard disk, CD,
folder disk and drop box services, which both Quadras now inherit from one
`MacHostServices` base. From the [[Macintosh IIfx]] it takes the I/O Processor
model, the SuperDrive behind it, and the bit-serial [[ADB]] bus. Two parts are
its own: the memory controller, and a microcontroller that holds the clock, the
parameter RAM and the power.

It starts System 7.5 and Mac OS 8.1 from a hard disk or a CD with 8 to 256 MB
of RAM, and shuts down and restarts from the Finder.

Every fact on this page carries its source:

- **ROM** — read out of the ROM image (checksum 3DC27823), or seen when that ROM runs on the 68040 core with a logging bus.
- **DCD3** — *Designing Cards and Drivers for the Macintosh Family*, third edition (Apple, 1992).
- **DN950** — *Macintosh Quadra 950 Developer Note* (Apple, 1992).
- **SVC** — Service Source, Quadra 900/950/AWS 95.
- **MAME** — the Quadra 700/900/950 driver, read for behavior, never transcribed (see [[Clean-Room Methodology]]).
- **Linux** — `arch/m68k/mac/` and `drivers/macintosh/via-cuda.c`, read for behavior, never transcribed.

## Summary

| | |
|---|---|
| Processor | 68040 at 33.33 MHz, FPU and MMU on chip (DN950) |
| RAM | four banks of four SIMMs, 4–64 MB per bank, 8 MB standard, 256 MB maximum (SVC, ROM) |
| ROM | 1 MB at `$4000 0000`, checksum 3DC27823 |
| Video | DAFB frame buffer, pseudo-slot 9, 1 MB video RAM expandable to 2 MB (DN950, SVC) |
| I/O bus clock | 24.28416 MHz, where the 900 and 700 have 15.6672 MHz (DN950) |
| Machine identity | VIA1 port A and `$56` = `$10`; Gestalt machine type 26 (ROM, DN950) |
| First System | 7.0.1 (SVC); last is Mac OS 8.1 |

What sets this board apart from every other OpenMac machine: **the 950 has no 343-0042 clock chip.** Time, parameter RAM, power and reset belong to a microcontroller that speaks the Egret protocol over VIA1's shift register (ROM; MAME calls the part "Caboose"). The ROM cannot read parameter RAM without it and retries forever.

## How the ROM recognizes the machine (ROM)

1. It tries each address decoder it knows, telling them apart by where VIA1 repeats and which addresses end in a bus error. The memory controller of the 700/900/950 is accepted when a longword read of `$5000 E000` does not end in a bus error. The decoder tried before it is rejected because VIA1 also answers at `+$8 0000`: on this board the I/O window repeats every `$4 0000` (DCD3).
2. It reads VIA1 port A with the port set to input and matches `PA & $56` against its product records: `$10` = Quadra 950, `$50` = Quadra 900, `$40` = Quadra 700.
3. The 950's record is at ROM offset `$38BC`. It gives: decoder kind 8, product kind 20 (Gestalt 26 = kind + 6), device flags `$07A3 1807`, feature flags `$0004 0924`, the RAM table (`$3B80`), the VIA setup tables (`$3B1A`, `$3B3E`).

Port A bit 0 is the diagnostic line (MAME: "Diagnostic Mode"). Low makes the ROM run its extended tests and end in a serial test monitor on any failure; it must read 1. MAME returns `$91` for the whole port.

Feature flags, as far as the ROM's own code shows: `(flags & $70) = $20` selects the microcontroller path for parameter RAM (the 700's record has `$00` there and uses the clock chip).

## Address map

Device flags `$07A3 1807` mark these entries of the decoder's table as present (ROM); DCD3 table 16-5 agrees on every address it lists.

| Address | Device | Model |
|---|---|---|
| `$0000 0000`–`$0FFF FFFF` | RAM, four banks | `quadra950/memctl.hpp` |
| `$4000 0000`–`$4FFF FFFF` | ROM (code runs at `$4080 0000`); also at zero until the first read here | as on the 650 |
| `$50F0 0000` | VIA1 | `via.cpp` |
| `$50F0 2000` | VIA2 (a real 6522) | `via.cpp` |
| `$50F0 8000` | Ethernet address PROM | 8 bytes |
| `$50F0 A000` | SONIC Ethernet (DP83932) | register stub, as on the 650 |
| `$50F0 C000` | I/O processor for the SCC (`+$20` = SCC in bypass) | `machine/iop.*` |
| `$5000 E000` | memory controller | `quadra950/memctl.hpp` |
| `$50F0 F000` | SCSI 0, internal (53C96), register n at `+n·$10` | `ncr53c96.hpp` |
| `$50F0 F402` | SCSI 1, external (53C96), register n at `+n·$10` | second instance |
| `$50F1 4000` | sound (Enhanced Apple Sound Chip) | `easc.hpp` |
| `$50F1 E000` | I/O processor for SWIM and ADB (`+$20` = SWIM in bypass) | `machine/iop.*` |
| `$5002 8000` | NuBus controller (DCD3) | stub |
| `$5800 0000` | diagnostic ROM; absent, must end in a bus error | bus error |
| `$F900 0000`–`$F91F FFFF` | video RAM | `dafb.hpp` |
| `$F980 0000`–`$F980 03FF` | DAFB registers | `dafb.hpp` |
| `$F1FF FFFF` … `$FEFF FFFF` | NuBus slots; empty slots must end in a bus error | bus error |

The ROM addresses the I/O window through `$50F0 0000`; the same devices answer anywhere in `$5000 0000`–`$53FF FFFF` (DCD3: "duplicate images"). The data ports of the two SCSI chips are at `$50F0 F100` and `$50F0 F502` (see "SCSI").

Interrupt levels (DCD3 table 16-7): 1 VIA1, 2 VIA2, 4 serial (the SCC's I/O processor), 7 NMI.

## Memory controller (`$5000 E000`)

All from the ROM unless noted. No public document describes the registers; DCD3 only names the chip (Memory Control Unit). MAME does not model it.

- Registers are longwords at `+0`, `+4`, … and **one bit wide**: the ROM loads a value by writing it to register 0, shifting right one place, writing it to register 1, and so on.
- At reset it loads 32 registers from `$138B 0810`, then writes `+$80` = 0, `+$A0`…`+$B4` = `$FFFF`, reads `+$48`, writes `+$84` = 1, `+$B8` = `$FFFF`.
- Registers 0–17 are **three bank boundaries of six bits each, in units of 4 MB**: boundary 1 = end of bank A, boundary 2 = end of bank B, boundary 3 = end of bank C; bank D runs from boundary 3 upward. The reset value gives 64/128/192 MB: four 64 MB windows.
- Registers 18–29 (`$4E2` at reset) are other settings; nothing reads them back except bit 18 once. Stored, not acted on.
- `+$A0` = `$FF` after each boundary is a strobe.

Sizing, from the ROM's routine at `$4BAD0` and the RAM table (step 4 MB; banks at `$0000 0000`, `$0400 0000`, `$0800 0000`, `$0C00 0000`, each 64 MB):

1. With the windows at 64 MB each, the ROM tests the four byte lanes at the start of each bank. All four dead = empty bank. Reads from an empty bank must not return what was just written.
2. It writes a signature at the top of the window and steps down to find where the bank repeats: a bank repeats through its window at its own size.
3. It then writes the boundaries so the banks sit back to back from zero, and tests RAM.

Checked against the ROM (bank sizes → the boundaries it writes): 16/0/0/0 → 16, 16, 16 MB; 4/16/0/0 → 4, 20, 20; 4/0/4/0 → 4, 4, 8; 0/4/0/0 → 0, 4, 4; 8/8/0/0 → 8, 16, 16; 32/0/0/0 → 32, 32, 32; 64/64/64/64 → 64, 128, 192.

**Legal RAM:** each bank is empty or 4, 8, 16, 32 or 64 MB (four equal SIMMs of 1, 2, 4, 8, 16 MB); any bank may be empty. Apple's own configurations use 1 MB and 4 MB SIMMs (DN950), 16 MB SIMMs for 256 MB (SVC). The model: bank chosen by comparing the address with the boundaries, offset within the bank = address modulo the bank's size.

## VIA1 (`$50F0 0000`)

Setup written by the ROM: port A all inputs; port B data `$C9`, direction `$F1`; PCR `$22`; ACR `$1C` (shift register out under external clock).

| Line | Direction | Use | Source |
|---|---|---|---|
| PA0 | in | diagnostic line, 1 = normal | MAME |
| PA1, PA2, PA4, PA6 | in | machine identity: 0, 0, 1, 0 | ROM |
| PA7 | in | reads 1 | MAME |
| PB3 | in | microcontroller: transceiver session, low = active | ROM, Linux |
| PB4 | out | microcontroller: VIA full | ROM, Linux |
| PB5 | out | microcontroller: system session | ROM, Linux |
| PB0, PB6, PB7 | out | not yet identified | — |
| CB1, CB2, shift register | | microcontroller clock and data | ROM, MAME |
| CA1 | in | 60.15 Hz tick, from VIA2 PB7 | ROM, MAME |

Port B bits 1 and 2, the clock chip's clock and enable on every earlier Macintosh, are inputs here.

## VIA2 (`$50F0 2000`)

Setup written by the ROM: port A direction `$80`; port B data `$03`, direction `$C8`; PCR `$22`; ACR `$C0`; timer 1 latch `$196E`.

| Line | Use | Source |
|---|---|---|
| PA0 | Ethernet interrupt, low = active | DCD3 16-6, MAME |
| PA1–PA5 | slots `$A`–`$E` interrupts | DCD3 16-6 |
| PA6 | built-in video interrupt | DCD3 16-6 |
| CA1 | any slot or video interrupt (falling edge) | MAME |
| CA2 | SWIM/ADB I/O processor interrupt, low = active | MAME; confirmed, the ROM's first request to that processor completes only with it |
| CB1 | sound interrupt | MAME |
| CB2 | SCSI interrupt, both chips | MAME |
| PB7 | timer 1 output, wired to VIA1 CA1 | ROM values, MAME |
| PB3, PB6 | outputs, not yet identified | — |
| PB5 | input, reads 1: this is a 950 board. The ROM's video code (start-up at `$FA3B8`, driver open at `$FC3EE`) takes a 0 as the slower board the same ROM also runs on (the Quadra 900): the video chip's faster configuration bit is left off and no 16-bit mode is offered | ROM, DN950 |
| PB0–PB2, PB4 | inputs, read `$CF` with PB5 aside (no NuBus transfer error) | MAME |

Timer 1 free-runs with its output on PB7: latch 6510 → one toggle per 6512 VIA clocks → 783 360 / 13 024 = 60.15 Hz. That is the tick every other Macintosh takes from video.

## The microcontroller: clock, parameter RAM, power, reset

A 6805-family part running the Egret protocol (Linux: `via-cuda.c`, Egret variant). It is not emulated at the chip level: there is no firmware image for it, so OpenMac implements the protocol (`quadra950/egret.hpp`).

Host to controller (ROM, routine at `$4B26E`; Linux): shift register to output, raise system session, load the byte, raise VIA full; the controller clocks the byte and the shift-register flag sets; lower VIA full; repeat per byte; lower system session to end.

Controller to host: it pulls transceiver session low and clocks in one attention byte that the host discards; the host raises system session; each following byte arrives when system session rises or VIA full falls, and the host acknowledges by raising VIA full; transceiver session is released with the last byte. The host may end early by lowering system session.

Packets: `01 cmd args…`, reply `01 00 cmd data…`. Commands the ROM sends before it reaches video, with counts from one run:

| Command | Meaning (Linux `cuda.h` names where they exist) | Count |
|---|---|---|
| `01 07 hi lo` | read parameter RAM | 45 |
| `01 0C hi lo data` | write parameter RAM | 57 |
| `01 02 hi lo` | read controller memory | 18 |
| `01 08 hi lo data…` | write controller memory | 78 |
| `01 03` | read time | 1 |
| `01 01 00` | automatic ADB polling off | 1 |
| `01 1B 00`, `01 1B 03` | one-second interrupt mode | 2 |
| `01 0E 00` | sound filter control | 2 |
| `01 21 00` | not named in the public headers | 1 |
| `01 20 01 00` | not named in the public headers; sent once while System 7.5 starts from a hard disk | — |

Parameter RAM is also reached as controller memory `$0100 + offset`: with empty PRAM the ROM writes its defaults there, among them `NuMc` at `$010C` (extended PRAM bytes `$0C`–`$0F`).

**The one-second tick** (ROM): after startup the ROM sends `01 1B 03`. From then on the controller offers a packet of type 3 each second. The ROM's shift-register interrupt routine (`$14912`) passes any type 3 packet to the procedure it keeps at its globals `+$28`, and that procedure (`$14BE2`) jumps straight to VIA1's one-second interrupt routine: nothing in the packet is read. The model sends the four header bytes `attention, 03, 00, 00`. This board has no other one-second source: VIA1's CA2 is not driven.

Every reply is limited by the host: it counts the bytes it asked for and ends the packet by lowering system session, so a reply may offer more than is taken.

**Power.** Shut Down from the Finder ends in the power-down packet (`01 0A`), after the System has flushed and unmounted its volumes; the model reports it and the front end ends the session. Restart never asks the controller: the System jumps to the ROM's start, which sends the power-on packets again. The reset packet (`01 11`) is modeled from the public command list and has not been seen sent. `01 21 00` goes out at every ROM start and `01 21 FF` once the System is up: taken as a switch for messages the controller would send by itself (the keyboard's power key); accepted, and none are sent. The keyswitch is not modeled: the machine behaves as with the key at "on".

**Clock.** Seconds since 1904 in the controller, read once by the ROM (`01 03`); the System then counts on the one-second packets. After 60 s of machine time the System's Time has advanced by 60.

## I/O processors (`$50F0 C000` serial, `$50F1 E000` floppy and ADB)

The same part as the IIfx (MAME: `applepic`) and one model serves both machines (`machine/iop.*`). The ROM's first act after reading the machine identity is to load 18 bytes of 65C02 code at `$7FEE` into the serial processor (bypass mode on), read them back and start it; a failure here stops the machine before memory is sized. Later the ROM loads the real firmware (about 18,000 writes to the serial processor in one run). The firmware is in the ROM (`iopc` resources: "IOP Async A/B", "IOP LocalTalk").

Wiring (MAME): serial processor interrupt → level 4; floppy/ADB processor interrupt → VIA2 CA2; the ADB line is the floppy/ADB processor's output 0 and its input pin; SWIM data requests → that processor's two request lines.

**The floppy works as wired:** the floppy chip in its ISM mode as the processor's peripheral, the mechanism on `/ENBL1`, the chip's one-byte line on the processor's request line A, exactly as on the IIfx (`machine/iop_floppy.hpp`). The ROM's firmware starts System 7 from a 1.44 MB disk to the Finder and writes to it. With a color desktop on screen the six colors of the Apple menu's logo are the same at 256 colors and Millions and within 5-bit rounding at Thousands, which settles the channel order of the direct modes.

**ADB works as wired:** with the IIfx's bit-serial ADB bus model on that pin pair (output through an inverter, as on the IIfx), the firmware the ROM loads polls the bus about 1.6 times a frame, and at the "no disk" screen the pointer follows the mouse, the button reaches `MBState` and keys reach `KeyMap`. The processors run on the IIfx's clock values in the model; the ADB timing the firmware produces with them is inside what the bus model accepts, so the open question about the 950's real clock does not block the keyboard and mouse.

In bypass mode the serial processor is transparent for the SCC's interrupt as well as its registers (ROM): self-test `$86` runs with the processor in bypass, enables the SCC's zero-count interrupt and counts two of them through the level 4 vector. The whole upper half of the host window (`+$20`…`+$3F`) is the SCC then: the self-tests use the data registers at `+$24` and `+$26`.

Open: the processors' clock. `iop.cpp` assumes the IIfx's main and I/O clocks; the 950's I/O clock is 24.28 MHz (DN950). MAME clocks them at 15.6672 MHz on both the 900 and the 950.

**The floppy drive behind the processor** (`machine/iop_floppy.hpp` serves the 950 and the IIfx. The messages below were read on the IIfx, whose board model decodes them; on the 950 the mechanism shows the same sequence: poll, track 79, motor off, eject). The SWIM runs in its ISM mode with one SuperDrive on connector 1. The firmware's idle poll, about twice a second, reads one line of the mechanism: disk-in-place while it believes the drive empty, the disk-changed latch once it has taken notice of a disk. It tells the host with messages on channel 1: `01` disk inserted, `02` disk changed. On `02` the System flushes the volume (a write request) and sends request `07`, eject; the firmware then steps to track 79, switches the motor off and strobes the eject, and only after that polls disk-in-place again. Requests seen: `01` initialize, `03` start polling, `05` set tag buffer, `06` drive status, `07` eject, `0A` write, `0B` read, `0D` cache control. So a disk may only leave through the firmware: the host's Eject raises the disk-changed latch with the disk in place and lets the Macintosh do the rest (1.5 s on the 950; a disk the firmware has not touched, or one not ejected four idle seconds later, is taken out directly).

**400K and 800K disks.** For a GCR disk the firmware leaves the chip in the same register set and writes `$44` to its setup register (bit 2: GCR) where a 1.44 MB disk gets `$20`. Set up that way the chip looks for no marks: every byte off the disk goes into its FIFO and the firmware finds the address and data headers itself. The model had only the mark search, so no 400K or 800K disk could be read behind an I/O processor, on the 950 or the IIfx; fixed in `machine/iop_floppy.hpp`. A disk that is not a startup disk is ejected by the ROM at power on, as on every Macintosh; put in with the Finder running, an 800K disk mounts, is written and is ejected through the Macintosh like a 1.44 MB one.

The chip's write FIFO is two bytes deep and both "room" bits of its handshake register say so. The 950's firmware writes one byte per request; the IIfx's writes two at a time, which the model takes cell after cell.

## Serial chip (behind the serial I/O processor)

Z8530, clocked at 7.8336 MHz (MAME). The ROM's self-tests ask two things of it the earlier machines' use never did (ROM): local loopback (WR14 bit 4: a transmitted byte comes back at the receiver, test `$85`), and the baud rate generator's zero-count interrupt (WR14 bit 0, WR15 bit 1, WR1 bit 0: one external/status interrupt per countdown, test `$86`, which requires two of them between 256 and 65,536 passes of its wait loop apart).

The chip's two request outputs are the serial processor's two DMA request lines (MAME wires the 900/950 as the IIfx; `machine/iop_serial.hpp`). At a System 7 start from a floppy the System arms a DMA receive on port B (control `$25`) and nothing more: the 16 bytes on port A and 10 on port B that leave the chip are the ROM's loopback self-tests. Nothing is attached to a serial port on any OpenMac machine.

## SCSI (`$50F0 F000`, `$50F0 F402`)

Two 53C96 chips, registers 16 bytes apart (ROM writes `+$30`, `+$50`, `+$80`, `+$90`, `+$B0`, `+$C0` on each during setup): the internal bus for the drives in the machine's bays, the external bus on the connector at the back. Interrupts of both chips share VIA2 CB2 (MAME). The video chip sits between the processor and both chips ("Turbo SCSI" in MAME's words): it holds their access timing and shows their data requests.

**Data request and data ports** (ROM `$98E9C`, `$99086`, `$992B0`; MAME for the bit meanings). The video chip's `+$24` (internal chip) and `+$28` (external) read back what was written with that chip's data request in bit 9. Bits 0–5 are access timing; bit 7 makes a read of the data port wait for the request and bit 8 a write, a wait that is never answered ending in a bus error; with both clear the access goes through unchecked. On the 950 the ROM writes `$41` to both (no waiting) and polls bit 9 itself before every move; on the slower board it writes `$1EC`. Each chip's data port is at its base `+$100`: `$50F0 F100` and `$50F0 F502`. The ROM moves a byte (`MOVE.B`: the last byte of a command, an odd byte) or a word (`MOVE.W`, eight or sixteen in a row for a block).

The ROM's transfers are those of the Quadra 650's ROM at other addresses: five command bytes into the chip's FIFO and the sixth through the data port with a count of one; data in bursts of sixteen bytes, each started with a transfer command, a wait for the count to run out and for the request, then eight word reads.

**The scan and two buses** (ROM `$98B40`). The ROM keeps one list of SCSI IDs for both buses: it selects an ID on the internal chip and, when nothing answers there, on the external one, and remembers per ID which chip answered. An ID is therefore used once across both buses. In OpenMac the first hard disk and the CD drive are on the internal bus, the network adapter on the external one, and the second hard disk on either (internal unless the configuration says it is an external drive).

Checked on the model: System 7.5 starts from a hard disk at 8, 32 and 256 MB; two disks, the drop box, Shut Down's flush, a CD through Apple's driver and through OpenMac's own, CD eject, a guest restart, Mac OS 8.1 starting from its CD onto a blank disk, a disk with Mac OS 8.1 installed, a second disk on the external bus, a 1 GB disk.

## Video (DAFB II, `$F980 0000`, video RAM `$F900 0000`)

The 650's video is this design inside its memory controller; one model serves both, with a variant for what differs. Everything below is from the ROM running on the model unless noted, and is held by a mode-matrix test (every display at both video RAM sizes and every depth) and the unit tests named "950 video".

**Video RAM.** 1 MB on the board, 1 MB in sockets (DN950, SVC). The ROM sizes it by writing `2MEG`, `1.5M`, `1meg`, `512K` at the top of each half megabyte, highest first, and reading back `1meg`, then `1.5M`, then `2MEG`. Empty sockets are modeled as an open bus.

**What tells the ROM it is a 950.** VIA2 PB5 high (see VIA2). With it the start-up code sets bit 11 of the configuration register (`+$10`), writes `$41` instead of `$1EC` to the two SCSI timing registers, and, when the chip's version (`+$2C` bits 11–9) is 2 or more and the DAC has two control registers, takes its display tables from a second set that includes the 16-bit modes.

**The DAC (AC842a).** Control port `+$220` is two registers chosen by the address register `+$200`. The ROM's test: 6 to the first, 0 to the second, and the low four bits of the first must still read 6. The second reads back with the part's version in its low four bits (1; MAME). First register: bits 4–2 depth (`000` 1 bit, `010` 2, `100` 4, `110` 8, `111` 32-bit pixels); 16-bit pixels are `111` with bits 2–1 both set and the second register's top two bits set (`$9E` or `$BE`, with `$C0`); bits 6–5 the pixel-bus clock divider (1, 2, 4) that the timing registers count in, switched in by bit 7.

Inference, one case: of the ROM's 36 modes only 32-bit pixels at 832×624 has bit 7 clear (`$3C`), and it is the one mode whose timing is written in whole dot clocks although bits 6–5 say 2.

**The DAC's ports are one byte wide, in the low byte of their long word** (`+$203`, `+$213`, `+$223`). The ROM's driver writes long words; Mac OS 8.1's own driver (in RAM) writes the address as a long word and each color byte with `MOVE.B (A0)+,3(A4)`. Each byte written or read at the data port is one step of the red, green, blue cycle. A byte access must never be turned into a read followed by a write: the read steps the cycle too, and the table comes out with every color in the wrong place (white turned pink under Mac OS 8.1 while the model did that).

**The color table is in the path at every depth.** At 1, 2, 4, 8 bits the pixel value is the entry number (entries 0–1, 0–3, 0–15, 0–255). At 32 bits the driver loads a 256-entry gamma ramp and each channel passes through it. At 16 bits it loads 32 entries at 0, 8, 16 … 247, 255: the entry a 5-bit value reaches when its top three bits are repeated below it. The 12-inch display's ramp starts at 5, the others' at 0.

**Clock generator (DP8531).** Sixteen 4-bit registers at `+$300`, `+$310` … `+$3F0`: 0–3 the feedback count, 4–6 the reference divider, 9 the output divider's power of two; reference 20 MHz (arithmetic after MAME). The ROM's values give Apple's dot clocks:

| Display | Registers 0–15 | Dot clock | Vertical rate |
|---|---|---|---|
| 12-inch RGB, 512×384 | `E500F00003564100` | 15.667 MHz | 60.15 Hz |
| 13-inch RGB, 640×480 | `EF00510003564100` | 30.238 MHz | 66.66 Hz |
| Portrait, 640×870 | `E700610001564100` | 57.273 MHz | 74.98 Hz |
| 16-inch, 832×624 | `E700B00002564100` | 57.273 MHz | 74.54 Hz |
| 19-inch, 1024×768 | `8F00F10001564100` | 80.000 MHz | 74.92 Hz |
| 21-inch, 1152×870 | `EB00620000564100` | 100.000 MHz | 75.06 Hz |

**Timing registers** (names from MAME): `+$140` first active count, `+$144` first count after the picture, `+$148` counts per line less 2, `+$14C` half-lines per scan, `+$15C` first active half-line, `+$160` first half-line after. Width = (`+$144` − `+$140`) × divider; height = (`+$160` − `+$15C`) / 2. The model takes its vertical blank rate from these and the dot clock. `+$100` bit 0 switches the display off (written with no monitor attached).

**Other registers:** `+$00`/`+$04` frame buffer base (bits 20–9, 8–5), `+$08` row length in 32-bit words, `+$0C` timing control and `+$10` configuration (stored), `+$1C` sense lines (a 0 bit drives a line low; the ROM reads before it writes, so the lines come up released), `+$20` reset (3, 7, 3, 2, 0 with waits), `+$24`/`+$28` the SCSI chips' timing, wait bits and data requests (see "SCSI").

**Monitor sense codes** (Apple's three lines, sense 2-1-0; a display grounds the lines that read 0). Plain codes: `000` 21-inch color, `001` portrait monochrome, `010` 12-inch RGB, `011` two-page monochrome, `100` NTSC, `101` portrait color, `110` 13-inch RGB, `111` nothing or an extended code. The 16-inch ties lines 0 and 2 together, the 19-inch lines 0 and 1. Each was checked against the raster the ROM then programs. The display list had two of these wrong until OpenMac 0.7.2 (it gave NTSC for the 12-inch and the monochrome two-page display for the 21-inch); the Quadra 650 shares the list and was wrong the same way.

**Depths the ROM offers** (ROM tables at `$FAFCE` and `$FB02E`, and the mode matrix; = DN950's table, plus the portrait display, which the note does not list):

| Display | 1 MB | 2 MB |
|---|---|---|
| 12-inch RGB | Millions | Millions |
| 13-inch, 16-inch RGB | Thousands | Millions |
| Portrait, 19-inch, 21-inch | 256 | Thousands |

Stored video mode: parameter RAM `$48` (`$80` + position in the display's depth list); `$49`/`$4A` the display's table number, `$4B` its sense code. A mode number past the list falls back to `$80`.

**One oddity, from the ROM:** its start-up table for the 12-inch display at 1 bit sets the base to `$E00` and starts the picture one line early (385 lines), and fills `$E00`–`$FFF` with black, while the guest draws from `$1000`. The driver's own tables for 2 bits and up are right (base `$1000`, 384 lines), but it does not rewrite the chip when 1 bit is also the stored depth. So a 950 started with a 12-inch display set to black and white shows a white screen with a black top line until something sets a mode. MAME notes the same values in the Quadra 700's ROM; the Quadra 650's ROM, a year newer, has them right. Shown as the registers say.

Built-in video is pseudo-slot 9 with its firmware in the system ROM: the slot scan reads the top byte of slots `$E` down to `$1` and skips 9 and 0.

## Sound (`$50F1 4000`)

Enhanced Apple Sound Chip, as on the 650. Interrupt on VIA2 CB1 (MAME). The startup chime is 16,440 bytes of compressed sound that the ROM pushes into the chip's FIFO for the chip to expand, 28 samples from every 15 bytes: 30,688 samples, 1.38 s. On empty parameter RAM it plays at the ROM's own volume, otherwise at the volume the System stored. The alert sound plays through the System's Sound Manager (about 0.3 s). The ROM's sound self-test (`$89`) reads the version at `+$800` (`$B0`), then writes and reads back `+$801` (2 bits), `+$806` (top 3 bits), `+$80A` (2 bits) and nine registers each from `+$F08` and `+$F28`; then, in mode 2, it fills `+$000`–`+$7FF` and reads every byte back: in that mode the sample memory is ordinary RAM.

## Ethernet (`$50F0 A000`, PROM `$50F0 8000`)

DP83932 at 25 MHz (DN950). The PROM holds the address bit-reversed per byte with an Apple prefix (`00:05:02` or `08:00:07`) and a checksum byte at offset 7 (MAME). The ROM touched four SONIC registers before video. Present, no link, as on the 650.

## NuBus and the processor-direct slot

Five slots `$A`–`$E` and a PDS that can stand in for slot `$E` (DCD3). All empty in OpenMac: every access ends in a bus error. The System's Slot Manager then lists four resources, all under slot 0, the logic board: the board itself (ID 21), built-in video (ID 227: display, video, hardware 28), the processor (ID 251) and built-in Ethernet (ID 253).

## Power-on order (ROM)

1. Decoder and machine identity (VIA1 mirrors, `$5000 E000`, VIA1 port A).
2. VIA1 and VIA2 setup, memory controller reset values.
3. Diagnostic ROM check at `$5800 0000`.
4. Serial I/O processor: bypass code loaded and verified.
5. Four parameter RAM bytes near `$F8` and four near `$78` through the microcontroller.
6. Chime.
7. Memory sizing, boundaries, RAM test.
8. Five self-tests, each called from the loop at `$46F7A` with its number in D7 and judged by D6 at `$46F7C` (zero = pass): `$84` SCC registers, `$85` SCC local loopback on both channels, `$86` SCC interrupt, `$87` VIA timers, `$89` sound. A failure is logged in PRAM (`$F0`–`$F7` test numbers, `$FC`–`$FF` the code) and startup continues; the log does not survive, because PRAM found invalid is cleared later in the same startup. All five pass on the model.
9. MMU on. Microcontroller driver, PRAM validation and defaults.
10. Serial processor again, both SCSI chips, timers, VIA calibration.
11. Slot scan, SONIC, video initialization (clock generator, timing, video RAM sizing, gray screen).
12. I/O processor firmware load.

From there the machine goes on to the gray desktop with the pointer, and to the System on its startup disk or the disk with the blinking question mark.

## Open points

- Whether the startup chime's pitch is right: only an ear can say.
- What VIA1 PB0, PB6, PB7 and VIA2 PB3, PB6 drive.
- The I/O processors' clock on this board (the model uses the IIfx's values; the floppy, the keyboard and the mouse work with them).
- The 12-inch display at 1 bit before a System sets a mode (the ROM's start-up table, see Video).
- System 7.0.1, the first System for this machine, has not been run on it.

## Related

[[Quadra 650]] · [[Macintosh IIfx]] · [[Video DAFB]] · [[SCSI 53C96]] · [[Architecture]] · [[Boot Process]]
