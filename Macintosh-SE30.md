# Macintosh SE/30

The Macintosh SE/30 is a compact Macintosh with a 68030 and a 68882 at 15.6672 MHz, a built-in 512x342 black-and-white screen, a floppy drive, a SCSI bus and a direct slot. In OpenMac it is an `Se30Machine`. Almost no chip on it is new to the project: the VIAs, the serial chip, the SCSI chip, the sound chip, the floppy chip, the clock chip and the ADB transceiver are the models the Macintosh Classic and the [[Macintosh IIfx]] already use. The board's own logic is new: the bank decode for RAM, the overlay, and the screen.

It starts System 6.0.8, 7.0.1, 7.1 and 7.5 from a floppy disk, a hard disk or a CD, with thirteen RAM sizes from 1 MB to 128 MB. The screen is drawn through the real video ROM file or through OpenMac's own. The SuperDrive is worked by the ROM's own driver. Hard disks, the CD-ROM drive and the network adapter share the one 5380 SCSI bus. Sound comes out through the stereo jack and through the mono speaker mix. The machine's state can be saved and restored.

Every fact on this page carries its source:

- **ROM** — read out of the ROM image (checksum 97221136, shared by the Macintosh II FDHD, IIx, IIcx and SE/30) or out of the 8 KB video ROM image (part 341-0650), or seen when that ROM runs on the 68030 core with a logging bus.
- **GMFH** — *Guide to the Macintosh Family Hardware*, second edition (Apple, 1990).
- **DCD3** — *Designing Cards and Drivers for the Macintosh Family*, third edition (Apple, 1992).
- **HW14** — Apple Technical Note HW14, "Macintosh SE/30 Info".
- **SVC** — Service Source, Macintosh SE/30.
- **MUM** — *MC68030 User's Manual*, third edition (Motorola, 1990).
- **MAME** — the Macintosh II driver (machine `macse30`), read for behavior, never transcribed (see [[Clean-Room Methodology]]).
- **Linux** — `arch/m68k/mac/` and `drivers/video/fbdev/macfb.c`, read for behavior, never transcribed.

## Summary

| Part | Chip | Where | OpenMac model |
|---|---|---|---|
| Processor | 68030 with its memory management unit, 15.6672 MHz | | `M68030` |
| Coprocessor | 68882 | | part of the processor model |
| ROM | 256 KB | `$4000 0000`, repeating | the ROM file |
| RAM | two banks of four SIMMs, 1 to 128 MB | from `$0000 0000` | `machine/se30/se30.cpp` (bank decode) |
| VIA1 | 6522 | `$50F0 0000` | `Via6522` |
| VIA2 | 6522 | `$50F0 2000` | `Via6522` |
| Serial | 8530 | `$50F0 4000` | `quadra/scc.hpp` |
| SCSI | 5380 | `$50F1 0000`, `$50F1 2000`, `$50F0 6000` | `machine/scsi.hpp` |
| Sound | Apple Sound Chip, first generation | `$50F1 4000` | `machine/asc.hpp` |
| Floppy | SWIM | `$50F1 6000` | `machine/direct_floppy.hpp` |
| Clock, parameter RAM | 343-0042 | VIA1 port B | `Rtc` |
| Keyboard, mouse | ADB transceiver | VIA1 port B and shift register | `adb.hpp` |
| Screen | 64 KB video RAM, no controller | `$FE00 0000` | `machine/se30/video.hpp` |
| Video ROM | 8 KB declaration ROM | `$FEFF E000` | the video ROM file, or `machine/se30/video_rom.hpp` |

The video ROM file is optional. Without it OpenMac uses its own, which gives the same answers to every call the System makes.

## How the ROM recognizes the machine (ROM)

The ROM routine at `$3F768` reads two lines and looks the result up in a four-byte table at `$3F7A0`:

| VIA1 port A bit 6 | VIA2 port B bit 3 | Machine number | Machine |
|---|---|---|---|
| 0 | 1 | 0 | Macintosh II |
| 0 | 0 | 1 | Macintosh IIx |
| 1 | 1 | 2 | Macintosh IIcx |
| 1 | 0 | 3 | Macintosh SE/30 |

VIA2 port B bit 3 is made an input for the read and its direction restored. The number goes to low memory `$0CB3`. Gestalt's machine type is that number plus 6 (9 for the SE/30), and `_SysEnvirons` gives 7 (HW14).

GMFH agrees: port A bit 6 is an identity input on the other machines and the screen-buffer select here (it reads high until the video ROM makes it an output), and port B bit 3 is "tied low (Macintosh SE/30)". MAME returns port B bit 3 high for its `macse30`, which the ROM's table would call a IIcx.

Device addresses do not depend on the machine: the routine that would choose a second set of addresses (`$073E`) is a stub that always answers "the first set".

The System's own Gestalt on this machine reports machine 9, processor 4 (68030), coprocessor 2 (68882), 24-bit addressing.

## Address map

DCD3 table 15-9, GMFH chapter 3, and the ROM running on the core. The ROM uses `$50F0 xxxx` for every device; the table gives `$5000 xxxx`. The device window repeats through `$5000 0000`–`$57FF FFFF`.

| Address | What | Source |
|---|---|---|
| `$0000 0000`–`$3FFF FFFF` | RAM, two banks (see "RAM") | DCD3, ROM |
| `$4000 0000`–`$4FFF FFFF` | ROM, 256 KB repeating; the ROM runs at `$4080 0000` | DCD3, ROM |
| `$50F0 0000` | VIA1, register n at `+n·$200` | DCD3, ROM |
| `$50F0 2000` | VIA2, register n at `+n·$200` | DCD3, ROM |
| `$50F0 4000` | Serial chip: B control `+0`, A control `+2`, B data `+4`, A data `+6` | DCD3, ROM |
| `$50F0 6000` | SCSI data with hardware handshake | DCD3, ROM `$0662` |
| `$50F1 0000` | SCSI registers, register n at `+n·$10` | DCD3, ROM |
| `$50F1 2000` | SCSI data without the handshake | DCD3, ROM `$065A` |
| `$50F1 4000` | Sound chip, `$800` bytes of buffers then registers from `+$800` | DCD3, ROM |
| `$50F1 6000` | Floppy chip, register n at `+n·$200` | DCD3, ROM |
| `$5800 0000`–`$5FFF FFFF` | 030 Direct Slot | DCD3 |
| `$F900 0000`, `$FA00 0000`, `$FB00 0000` | Direct-slot card answering as slot `$9`, `$A`, `$B` | DCD3 table 15-12 |
| `$FE00 0000`–`$FEFE FFFF` | Video RAM, 64 KB repeating | GMFH ch. 12, ROM |
| `$FEFF 0000`–`$FEFF FFFF` | Video ROM, 8 KB at the top (`$FEFF E000`) | DCD3, ROM |

- **Unanswered addresses** end in a bus error after 44 µs (DCD3). The ROM relies on it: it reads `$5800 0000` first thing after reset looking for a diagnostic ROM (`$AAAA5555` there would be jumped into), and the Slot Manager reads `$F9FF FFFF` to `$FDFF FFFF` and takes five bus errors (ROM).
- **Devices never fault.** Right after its checksum the ROM reads SCSI register 1 and two floppy registers with a handler that retries forever on a bus error (ROM `$2AD6`, `$2AFC`).
- **`$50F1 8000`, `$50F1 C000`, `$50F0 8000`** are named in the ROM image as a second set of addresses for sound, floppy and SCSI handshake. Every use sits behind `BSR $073E / BNE`, and `$073E` always returns equal, so they are never touched (ROM).
- **Every device is an 8-bit port** on the top byte of the data bus, and so are the video RAM and the video ROM (GMFH ch. 2). A long word to the screen is four bus cycles. The video ROM's format block says byte lanes `$0F`: consecutive addresses, one byte each (ROM).
- **Wait states** (GMFH ch. 3): one for each RAM and ROM access; one for the floppy chip and for SCSI without handshake; two for sound reads and one for sound writes; the serial chip needs 2.2 µs between accesses; the VIAs are synchronous with their own clock. All of these are modeled (see "Speed").

## Overlay (ROM, GMFH, DCD3)

At power on the ROM answers in the whole RAM space and RAM is not reachable. VIA1 port A bit 4 is the overlay line and reads high while the port is an input. The ROM's sixth instruction after the diagnostic-ROM check writes `$3D` to VIA1's direction register A with the output latch at 0, which drives bit 4 low and switches the overlay off. A write under the overlay is lost; the ROM does not need it.

## RAM (ROM, GMFH, SVC)

Two banks of four equal 30-pin SIMMs. VIA2 port A bits 7–6 are outputs the ROM sets to the size of bank A's chips, and the board uses them to place bank B:

| Bits 7–6 | Bank A's SIMMs | Bank A holds | Bank select line |
|---|---|---|---|
| 00 | 256 KB | 1 MB | A20 |
| 01 | 1 MB | 4 MB | A22 |
| 10 | 4 MB | 16 MB | A24 |
| 11 | 16 MB | 64 MB | A26 |

**One address line selects the bank** (0 = bank A, 1 = bank B). Lines above it are not decoded, each bank repeats by its own size, and an empty bank does not answer. This is read out of the ROM, not out of a document: the ROM's sizing and its address test both expect a write at 2 MB in a 1 + 1 MB machine to land on address 0, and a write at 5 MB in a 4 + 1 MB machine to land on 4 MB. A decode that sends every address from the boundary upward to bank B makes the ROM find 5 MB in a 1 + 1 MB machine.

**How the ROM sizes** (`$35A4`): it tries bank A as 64, 16, 4 and 1 MB by setting the bits and probing the half-way address. Then it walks its table of totals (`$366E`: 1, 2, 4, 5, 8, 16, 17, 20, 32, 64, 65, 68, 80, 128 MB), probing the first address past each one, with a table of addresses that must not change (`$3682`). Before reading back it writes `$FFFFFFFF` to address 4 twice, so that a floating bus does not return the value just written.

OpenMac offers thirteen RAM sizes: 1, 2, 4, 5, 8, 16, 17, 20, 32, 65, 68, 80 and 128 MB. Every one starts to the desktop (ROM):

| Bank A + B | RAM found |
|---|---|
| 1 + 0, 1 + 1 | 1, 2 MB |
| 4 + 0, 4 + 1, 4 + 4 | 4, 5, 8 MB |
| 16 + 0, 16 + 1, 16 + 4, 16 + 16 | 16, 17, 20, 32 MB |
| 64 + 1, 64 + 4, 64 + 16, 64 + 64 | 65, 68, 80, 128 MB |

- **64 MB in bank A alone does not start**, as on the real machine. The cause is in the ROM: start-up test 5's table (`$3A00`) pairs each total with the address a write past the end must land on, and for 64 MB it says address 0, which only a second bank would give. The machine never chimes, and the ROM goes to its failure routine at `$2C3C` with the test number in D7. OpenMac reproduces the failure without help.
- **The larger SIMMs go in bank A.** Otherwise the ROM finds only bank A plus as much of bank B as bank A's size: 1 + 4 and 1 + 16 give 2 MB, 4 + 16 and 4 + 64 give 8 MB. With bank A empty and bank B filled the sizing never ends.
- **The ROM is not 32-bit clean.** By itself a System uses 8 MB. The machine reports the full size in `MemTop` (`$0108` = `$0800 0000` with 128 MB).
- **The start-up RAM test covers the first 8 MB only** (test 3 at `$3786`, a three-pattern test, bank by bank). With memory cycles at their real length it ends about 5 seconds after reset with 4 MB, and about 9 seconds with 8 MB or more. The chime starts 0.22 s after reset whatever the size.

## VIA1 (`$50F0 0000`)

GMFH tables 4-5 and 4-14; ROM for the values.

| Port A | Direction | Use |
|---|---|---|
| 7 | in | serial wait/request, both channels wired together |
| 6 | in, then out | reads high (identity); the video ROM makes it the screen-buffer select: 1 = main, 0 = alternate |
| 5 | out | floppy head select (SEL) |
| 4 | out | overlay, 1 = ROM over RAM |
| 3 | out | synchronous modem clock select |
| 2–0 | out | unused |

The ROM drives bit 0 and reads bit 1, looking for a factory loop-back plug (`$2A7C`). With none, bit 1 reads high and nothing happens.

| Port B | Direction | Use |
|---|---|---|
| 7 | out | sound enable, kept for old software |
| 6 | in, then out | screen interrupt: 0 = enabled, 1 = disabled and cleared |
| 5, 4 | out | ADB state |
| 3 | in | ADB interrupt, 0 = asking |
| 2, 1, 0 | out, out, in/out | clock chip: enable (0 = on), clock, data |

Control lines: CA1 = the 60.15 Hz tick (VIA2 port B bit 7), CA2 = the clock chip's one-second pulse, CB1/CB2 = ADB clock and data through the shift register. Interrupt level 1.

ROM set-up (`$06F2`): port A `$01`, direction A `$3F`; port B `$07`, direction B `$87`; all interrupts off. Later the auxiliary control register is `$1C` during ADB start-up and `$0C` afterwards, and CA1, CA2 and the shift register are enabled (`$07`). The video ROM adds bit 6 to both direction registers.

## VIA2 (`$50F0 2000`)

GMFH tables 4-9, 4-15, 4-20, 4-27; DCD3 for the slot interrupt.

| Port A | Direction | Use |
|---|---|---|
| 7, 6 | out | RAM-size bits |
| 5 | in | slot `$E` interrupt = the screen, 0 = asking |
| 4, 3 | in | slots `$D`, `$C`: nothing there, read high |
| 2, 1, 0 | in | slots `$B`, `$A`, `$9`: the direct slot's three interrupt lines |

| Port B | Direction | Use |
|---|---|---|
| 7 | out | timer 1's output, the 60.15 Hz tick to VIA1 |
| 6 | in | tied low: sound is always stereo |
| 5, 4 | in | slot transfer status, 00 = no error |
| 3 | in | tied low: the machine's identity |
| 2 | out | power off; reaches the direct slot only |
| 1 | out | bus lock |
| 0 | out | 0 = the 68030's caches disabled |

Port B reads `$87` when nothing drives it. MAME returns bit 6 high; GMFH says it is tied low, and with it low System 7.5's Sound Manager runs the chip in stereo and fills both buffers.

| Control line | Flag | Source | Edge |
|---|---|---|---|
| CA1 | bit 1 | all slot interrupts ORed, low = asking | falling |
| CA2 | bit 0 | SCSI data request | Linux sets rising |
| CB1 | bit 4 | sound chip | falling |
| CB2 | bit 3 | SCSI interrupt | Linux sets rising |

Interrupt level 2. The ROM leaves the peripheral control register at 0 and enables only the slot interrupt (`$82` to the enable register at `$01FA`); its SCSI Manager polls. Which polarity the SCSI lines should have at VIA2 is not known: Linux flags a rising edge, MAME inverts the interrupt, and nothing in the ROM enables them.

ROM set-up (`$0714`, `$074C`): direction A `$C0`; port B `$05`, direction B `$80`; timer 1 free-running with its output on bit 7, latch `$196E` (6510): the output flips every 6512 VIA clocks, 60.15 Hz.

**Resting levels.** The slot and sound lines (CA1, CB1) rest high. The SCSI chip's two outputs are active high, so CA2 and CB2 rest low. The levels must be set after reset, or the first falling edge is lost.

## Clock and parameter RAM (ROM)

The 343-0042 chip on VIA1 port B bits 2–0, with the extended commands for 256 bytes. The existing `Rtc` model answers the ROM's whole conversation (586 commands in a start-up) with no change. The one-second pulse goes to VIA1 CA2.

**The System's clock starts behind the chip.** The ROM reads the chip part of the way through its RAM test and tests the rest with interrupts off, so the one-second pulses of that stretch are never counted. The System's `Time` (`$020C`) is 1 to 2 seconds behind the chip with 4 MB and about 5 behind with 8 MB or more, whatever the System, and keeps that distance with no drift over 400 seconds. The chip itself keeps the right time, and a restart reads it again.

## Keyboard and mouse (ROM)

The ADB transceiver as on the Macintosh SE and Classic: state on VIA1 port B bits 5–4, interrupt on bit 3, bytes through the shift register clocked from outside. With the Classic's transceiver model and its timing scaled to this clock (a byte completes about 0.69 ms after the state change), ADB start-up completes and the ROM polls. Without a transceiver the ROM waits forever at `$6DD8`.

## SCSI (ROM, GMFH ch. 11, DCD3)

A 5380. The ROM sets three faces in low memory at `$0652`:

| Low memory | Address | Use |
|---|---|---|
| `SCSIBase` `$0C00` | `$50F1 0000` | the eight registers, n at `+n·$10` |
| `SCSIDMA` `$0C04` | `$50F1 2000` | the data register through `/DACK`, cycle completed at once |
| `SCSIHsk` `$0C08` | `$50F0 6000` | the data register through `/DACK`, cycle held until the chip's data request |

- **The two data faces reach the chip's data register whatever the offset.** The ROM reads at `+$60` and writes at `+0` on both (`$26A90`, `$26AEC`). On the register face, register 6 read without `/DACK` shows the byte and takes nothing.
- **The handshake face** holds `/DSACK` until the data request (GMFH ch. 3 and 11). With no request the board's watchdog ends the cycle in a bus error 44 µs on (DCD3: any cycle longer than that), 689 processor clocks.
- **Data request reaches VIA2 CA2 and the chip's interrupt reaches VIA2 CB2**, both high when asserted. The ROM enables neither: its SCSI Manager polls.

**The ROM's transfer routine** (`$26A28`):

| Call | Face | How |
|---|---|---|
| `SCSIRead`, `SCSIWrite` (polled) | `$50F1 2060` / `$50F1 2000` | each byte waits for the data request in a loop that also watches the phase |
| `SCSIRBlind`, `SCSIWBlind` | `$50F0 6060` / `$50F0 6000` | waits for the first data request, then moves long words with no check: the board's handshake paces each byte |

- After the last byte of a write the ROM loops until the data request comes or the phase matches (`$26B06`). System 7.1's version waits until the request comes or the phase has changed. Both are satisfied by a target that keeps Data Out for a while and then presents Status, which is what a drive does. The model gives every target 100 µs there; no document gives a figure.

## Sound (ROM, GMFH ch. 13)

The first-generation [[Apple Sound Chip]] (the version register at `+$800` reads `$00`). The start-up chime (`$5E4A`) loads the four 512-byte wavetables and sets the four voices' phase steps at `+$814`…`+$82C`. The interrupt goes to VIA2 CB1. Sound is always stereo (VIA2 port B bit 6 low).

- **The jack and the speaker.** The chip's two channels go to the stereo jack, and a mixer gives their sum to the one speaker. The model gives both: the stereo pair for the jack and the mono mix for the speaker.
- **The chime** is four voices of the chip's own synthesis (mode 2, one channel to both outputs), 0.69 s long, starting 0.22 s after reset.
- **The alert sound.** System 6.0.8 and 7.1 play it with the chip's synthesis (a quarter of a second). System 7.5's Sound Manager plays samples: it sets the control register to `$02` (stereo), fills both 1 KB buffers, refills them at each half-empty interrupt, and leaves the chip in sampled mode with empty buffers afterwards. The first alert sound after a start-up under System 7.5 is short and quiet; the second and later ones are whole (0.26 s).

## Floppy (ROM)

A SWIM at `$50F1 6000`, sixteen addresses `$200` apart, wired straight to the processor. Head select is VIA1 port A bit 5. The model is `DirectFloppy` (`machine/direct_floppy.hpp`): the chip, one SuperDrive on the first connector, nothing on the second, and the disk media. The order of work around a chip access is the Classic's, which runs its own ROM's driver the same way.

- Start-up sets the IWM mode register to `$17` and waits for it to read back (`$06BC`).
- The driver's start-up switches the chip to its second register set and back: it checks that the chip is a SWIM and leaves it in IWM mode.
- It then reads the drive's status lines through the four address lines CA2, CA1, CA0, SEL, the same way the Classic's driver does.
- With the sense line reading "disk in place" and no data, the ROM draws the disk with an X and calls the driver's eject (`_Control`, code 7, reference -5). With "no disk" it draws the blinking question mark.
- The driver reads and writes **1.4 MB disks through the chip's second register set** (the chip finds the marks and checks the CRC) and **400K and 800K disks in IWM mode** (the driver frames the nibbles itself). Both work at this clock with the drive model's timing scaled to 15.6672 MHz.
- System 6.0.8, 7.0.1 and 7.1 start from their 1.4 MB disks to the Finder. A writable start-up disk comes back changed and the machine starts from it again; a locked one comes back byte for byte.
- **The Macintosh's own eject** (Command-Shift-1, the Finder's Eject) commands the mechanism, which throws the disk out about 0.75 s later.
- **A disk pulled out from under a mounted volume is never noticed.** The driver only looks at a drive it believes is empty, as on the real machine, where the disk cannot leave without the eject motor. So the application's Eject does not pull the disk: it asks the File Manager (`_FlushVol`, `_Eject` on drive 1) at the guest's next event call, and the disk leaves through the mechanism. With no volume on line, or four seconds after an unanswered request, the disk is taken out directly.

## Screen (GMFH ch. 12, ROM, HW14)

- 64 KB of video RAM answering through all of slot `$E`'s space. The driver's addresses are `$FEE0 8040` (main buffer) and `$FEE0 0040` (alternate): the Slot Manager's `$Fss0 0000` form, which in 24-bit mode is `$E0 8040` and reaches the board as `$FE00 8040`. Both must work. Each buffer is 342 rows of 64 bytes, 21,888 bytes; a 0 bit is white.
- VIA1 port A bit 6 picks the buffer shown: 1 = main (`+$8040`), 0 = alternate (`+$0040`).
- Timing: dot clock 15.6672 MHz; a line is 704 dots (512 shown); a frame is 370 lines (342 shown); 60.15 Hz. A frame is exactly 260,480 processor clocks.
- **Interrupt:** the screen raises slot `$E`'s request at the start of vertical blanking while VIA1 port B bit 6 is low, and holds it until bit 6 goes high. The driver's handler raises bit 6 and lowers it again, then runs the slot's tasks. MAME and Linux treat it the same way.
- What the screen shows after a failed start-up test is not known. The ROM plays its error chime (`$5E5A`), then waits on the serial port (`$2EDC`), and draws nothing, so a real machine shows whatever its video RAM powered up with. The model's video RAM starts as zeros: a white screen.

| Part | Where | What it does |
|---|---|---|
| Start-up routine | `$005C` | removes resource 160; makes VIA1 PA6 and PB6 outputs, both high (main buffer, interrupt off); fills both buffers with gray |
| Open | driver `+$38` | 12 bytes of storage; installs the slot interrupt handler; lowers PB6 |
| Control | `+$7C` | 0 reset (the main buffer shown and grayed; answers mode `$80`, page 0, `$FEE0 8040`), 1 nothing, 2 set mode (mode `$80` only; page 0 = main, 1 = alternate; answers the buffer's address), 5 gray: fills the buffer being shown whatever page is named, and never an error, 7 interrupt on (0) or off; 3, 4, 6, 8 and up answer -17 |
| Status | `+$16E` | 1 nothing, no error; 2 mode `$80`, the page shown, its address; 3 writes a whole 24-byte color table at the pointer whatever entries are asked for (a new seed from `_GetCTSeed`, flags `$8000`, last entry 1, white, black); 4 two pages whatever mode is named; 5 base address (see below; -18 past page 1); 7 a zero word with the interrupt on or off; 0, 6, 8 and up answer -18 |
| Close | `+$15C` | removes the handler, raises PB6 |
| Interrupt handler | `$0420` | PB6 high then low; `JVBLTask` with the slot number |
| One mode | `$06E4` | base offset `$8040`, 64 bytes a row, 342 x 512, 1 bit, 72 dpi |

One oddity: status 5 (base address) answers `$FEE0 0040` for page 0 and `$FEE0 8040` for page 1, the reverse of what set mode does. These answers were seen call by call through the System's own `_Control` and `_Status` under System 6.0.8 and 7.5.

**OpenMac's own video ROM** (`machine/se30/video_rom.hpp`, used when no file is given) has the same two resources, board ID, types, names and mode block, with a start-up routine and a driver written for it in 68000 code. Its answers to every call above, the start-up routine's gray and the desktop's picture are identical to the real ROM's under both Systems. The vendor entries say OpenMac. A resource 160 for the other operating system is not there.

## Speed (GMFH ch. 3, MUM)

The processor model's instruction times are the 68030 manual's cache-case times: two clocks for an operand's bus access, nothing for an instruction fetch. The board's cycles are longer, and the board hands the difference to the processor:

| Cycle | Clocks | Source |
|---|---|---|
| RAM, ROM | 4 (an asynchronous cycle of three with one wait state), whatever the operand's size | GMFH ch. 3 |
| Floppy chip, SCSI chip | 4 a byte | GMFH ch. 3 |
| Sound chip | 5 a byte read, 4 written | GMFH ch. 3 |
| Serial chip | 4, and a second access held until 2.2 µs (35 clocks) after the first | GMFH ch. 3 |
| VIA | from the VIA's next clock edge to half a VIA clock later: 10 to 29 | GMFH ch. 3 ("synchronous"); the rule is the IIfx model's |
| Video RAM and ROM | 4 a byte | no document; taken as the other devices' |
| An address nobody answers | 689 (44 µs), then the bus error | DCD3 |
| An instruction fetch the 68030's cache cannot answer | the memory cycle's 4 | the manual's times leave it out |

Every device is an 8-bit port, so a long word to the screen is four cycles: 16 clocks.

The processor's own times follow sections 11.3 to 11.5 of the MC68030 manual (MUM): what the end of one instruction and the start of the next share (instruction overlap), the clock an operand in the data cache saves (data-cache hits), and the tail a longer bus cycle leaves (wait-state tails).

**Speedometer 3.06** under System 7.5, "Mac Classic = 1.0", against a real SE/30's published figures (Low End Mac, System 7.5.5):

| | OpenMac | Real SE/30 |
|---|---|---|
| CPU | 4.32 | 4.25 |
| Graphics | 3.88 | 3.71 |
| Math | 6.85 | 6.70 |

The CPU test is one loop, a bubble sort of 2,048 words, entirely in the instruction cache; a hand count from the manual's tables gives 4.31. What is left on graphics is the screen memory's bus cycle, which no document gives: the guide says the processor shares that memory with the video circuits and nothing more. The value taken is the other devices' 4 clocks a byte. Math is the System's numerics package in ROM working the 68882, so it follows ROM fetches; the 68882's own times are the manual's.

The timing constants the ROM measures at start-up (`$0560`, loop passes in one VIA1 timer 2 period of 783 clocks, 1 ms) come out with the cycles in as `TimeDBRA` (`$0D00`) 2,608, `TimeSCCDB` (`$0D02`) 401 and `TimeSCSIDB` (`$0DA6`) 977. A real machine's figures are not known.

## The 32-Bit System Enabler (System 7.1)

The ROM is not 32-bit clean, so System 7.1 reaches more than 8 MB through the 32-Bit System Enabler. What it does on this machine, read off its behavior:

- About a second into a start-up from a disk it is on, with interrupts off, its code near the top of the first 4 MB calls the ROM's own start-up routines (`$40800300`, `$408004B6`, `$40800D0A`, `$40800464`, `$40800E22`, `$40800E80`, `$408002CA`), builds a new System heap at `$2000` (the ROM's is at `$1E00`) and a new unit table, and has the ROM load drivers and the System file again. The System is built a second time without a restart: nothing passes the ROM's entry. Low memory then has `MMFlags` at `$1EFC` as on the 32-bit clean ROMs.
- It sets the RAM-size bits to 11 whatever the SIMMs are, so bank B answers from `$0400 0000`, and maps it back behind bank A with the memory management unit. The 24-bit map is `TC = $80F84500` with its own tables in the heap; while the Enabler works it uses a 32-bit map, `TC = $80F05750`, three levels, 32 KB pages.
- 32-bit addressing is parameter RAM byte `$8A`, the Memory control panel's switch. With it on, Gestalt `'addr'` is 7 and all of 16 to 80 MB is the System's.
- With 128 MB (64 + 64) and the Enabler the machine does not start: the Enabler clears part of its own code while it builds its memory map at that size, and runs into it. Whether a real machine does the same is not known. Without the Enabler, 128 MB starts and the System uses 8 MB.

## System 7.5: a system error after a click beside the menus

Under System 7.5 the Finder can stop with "Sorry, a system error occurred" (illegal instruction or address error) the moment an Apple menu item is chosen. It is the System's own software and this ROM, reproduced exactly; nothing in the machine is involved.

- **What sets it off.** The first press in the menu bar after start-up lands where no menu is (the clock, the empty part of the bar, left of the Apple) or is released within about a sixtieth of a second on a menu's title. Nothing shows. The next choice from the Apple menu then stops the Finder as its item blinks.
- **Why.** The Apple Menu Options control panel (version 1.0) puts its own drawing routine into the Apple menu's record when a menu is pulled down, keeping the menu's own in a variable, and puts that back when the button comes up. When the button comes up with no menu ever pulled down it puts back a variable it never filled: zero. For a menu with no drawing routine this ROM calls a three-instruction stand-in at `$11280` that takes 12 bytes of parameters off the stack where the caller pushed 18; the caller's return then lands in the menu's handle.
- **Where else.** The Macintosh IIfx's ROM has a different Menu Manager: with the same disk and the same clicks the menu item works. The Macintosh Classic's ROM has the same stand-in (`$CD20`).
- **How to avoid it.** Apple Menu Options ▸ Submenus ▸ Off (the control panel then leaves the menu alone). Otherwise, opening any menu once after a start-up fills the variable; once the fault has been set up it stays until a restart.

Whether a real SE/30 shows it has not been seen on one; every step is the System's and the ROM's own code acting on their own memory.

## Related

[[Macintosh IIfx]] · [[Quadra 950]] · [[Apple Sound Chip]] · [[ADB]] · [[Architecture]] · [[Boot Process]] · [[Clean-Room Methodology]]
