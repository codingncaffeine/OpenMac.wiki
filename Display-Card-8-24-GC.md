# Display Card 8•24 GC

The Macintosh Display Card 8•24 GC ("Dolphin", 1990) is Apple's accelerated
NuBus video card: a 30 MHz AMD Am29000 RISC processor with its own memories,
a display engine, and a NuBus master interface. With Apple's 8•24 GC software
installed, System 7 hands QuickDraw itself to the card — GC QuickDraw runs on
the Am29000, and the Macintosh only ships it commands. OpenMac models the card
in the [[Macintosh IIfx]]'s slot `$9`, executing the user-supplied declaration
ROM and Apple's card-side software unmodified on its own [[CPU Am29000]].

The result: the IIfx desktop is drawn by the accelerator, from the "Welcome to
Macintosh" rocket at startup through a live color Finder, in every depth the
card supports. This page is the card's hardware and protocol reference and the
record of how it was brought up. The processor itself is on [[CPU Am29000]].

## Setting it up: getting the rocket

These instructions assume the IIfx is already set up in OpenMac: the IIfx ROM
is loaded, and the Mac starts from your hard disk image into System 7 and
reaches the Finder. The 8•24 GC software is for **System 7.0, 7.0.1 or 7.1**;
Apple's read-me says it must not be used under System 6 and is not fully
compatible with System 7.5.

### What you need

Two files, neither of which OpenMac ships:

1. **The 8•24 GC card ROM** — **`341-0266_1.1.BIN`**, 64 KB (65,536 bytes).
   Apple part 341-0266, version 1.1.
2. **Apple's 8•24 GC software, version 7.0.1** — the disk image
   **`Apple 8•24 GC Software.hda`** (1 MB). The same software also circulates
   as the archive **`Apple_8-24_GC_Software.sea_.bin`** (747,264 bytes).
   Either one contains the control panel file **`8•24 GC`** (a Macintosh
   file, so it has no extension), which is the only piece that gets installed.

### Where each one goes

Both files stay on your computer. Only the control panel that is inside the
software disk goes into the Mac.

| File | What it is | Where it goes |
|---|---|---|
| **`341-0266_1.1.BIN`** (65,536 bytes) | The card's ROM chip: Apple part 341-0266, version 1.1 | **On your computer only.** Choose it in OpenMac with **Machine ▸ 8•24 GC Card ROM…**. It is never copied into the Mac |
| **`Apple 8•24 GC Software.hda`** (1 MB) | A disk image of Apple's 8•24 GC software disk. Inside the Mac it shows up as a disk named *Apple 8•24 GC Software* | **On your computer only.** Drag the `.hda` file onto the OpenMac window to put the disk on the Mac's desktop |
| **`8•24 GC`** (no extension, about 460 KB) | The control panel. It is a Macintosh file that lives on the software disk above, in the folder *8•24 GC SW 7.0.1 (for System 7)* | **Inside the Mac**, on the startup disk, in the **Control Panels** folder that is inside the System Folder: *System Folder ▸ Control Panels ▸ 8•24 GC* |

> **The `.BIN` file does not go in the System Folder.** It is the card's
> hardware, not software for the Mac, and the Mac ignores it there. The rocket
> comes from the `8•24 GC` control panel. With the card ROM chosen but no
> control panel installed, the Mac starts normally with **no rocket at all** —
> not even the crossed-out one.

The one control panel file is the whole of the software: the startup
extension that draws the rocket, the `.GraphAccel` driver, and the GC
QuickDraw code that gets loaded into the card. Nothing else has to be
installed.

The software disk also carries a second folder, *8•24 GC SW 1.1 (for System
6)*; that one is untested in OpenMac.

### Steps

Start with OpenMac running the IIfx, at the Finder.

1. **The card ROM (`341-0266_1.1.BIN`).** Choose **Machine ▸ 8•24 GC Card
   ROM…** and pick `341-0266_1.1.BIN`. *Where it goes:* nowhere — it stays on
   your computer and OpenMac remembers the path; do not copy it into the Mac.
   The IIfx restarts with the real card in slot `$9` and starts up to the
   Finder again. Nothing is accelerated yet and there is no rocket.
2. **The software disk (`Apple 8•24 GC Software.hda`).** Drag
   `Apple 8•24 GC Software.hda` from your file manager and drop it on the
   OpenMac window. OpenMac asks to restart the Mac so the disk appears; say
   yes. (If a host folder or the drop box is open, OpenMac asks to close it
   first — say yes to that too.) *Where it goes:* the `.hda` file stays on
   your computer; after the restart the Mac's desktop shows a second disk,
   under the startup disk, named *Apple 8•24 GC Software*.
3. **Find the control panel (`8•24 GC`, no extension).** In the Mac,
   double-click the *Apple 8•24 GC Software* disk, then double-click the
   folder ***8•24 GC SW 7.0.1 (for System 7)***. Inside is one icon,
   ***8•24 GC***. That icon is the file to install.
4. **Show the System Folder.** Double-click your startup disk (the top disk
   icon on the Mac's desktop) so its window shows the *System Folder*.
5. **Install the control panel.** The file has to end up in the **Control
   Panels** folder, which is a folder *inside* the System Folder. Either way
   of getting it there works:
   - open the *System Folder*, then drag the ***8•24 GC*** icon onto the
     ***Control Panels*** folder inside it; or
   - drag the ***8•24 GC*** icon onto the closed ***System Folder*** icon.
     The Finder says control panels need to be stored in the Control Panels
     folder and asks whether to put it there; click **OK**, and the Finder
     moves it into Control Panels for you.

   *Where it ends up:* **startup disk ▸ System Folder ▸ Control Panels ▸
   8•24 GC**. Not loose in the System Folder itself — there the rocket comes
   up crossed out. This is the only file that goes inside the Mac.
6. **Restart the Mac.** Choose **Special ▸ Restart** in the Mac's menu bar.

During that startup the 8•24 GC icon appears at the bottom left of the screen
and its rocket lifts off and climbs the left edge. That is the card's Am29000
being released to run GC QuickDraw; from there on the desktop is drawn by the
accelerator.

**If your copy of the software is `Apple_8-24_GC_Software.sea_.bin`** instead
of the `.hda`: in place of step 2, turn on **File ▸ Drop Box ▸ Keep Drop Box
on the Desktop** and drop the `.sea_.bin` file on the OpenMac window. It
appears inside the Mac, in the drop box disk, as a self-extracting archive;
double-click it there to unpack the same two folders, then carry on from
step 3 with the unpacked ***8•24 GC SW 7.0.1 (for System 7)*** folder.

Apple's read-me, which ships on the software disk, describes the install the
same way:

> **HOW TO INSTALL THE 8•24 GC SOFTWARE**
>
> 1. Insert the 8•24 GC disk into your computer's floppy disk drive.
> 2. Drag the 8•24 GC icon to the system folder on your startup disk. System 7
>    will install this in the Control Panels folder for you.
> 3. You will need to restart your Macintosh for the software to be fully
>    installed.
>
> **AFTER YOU INSTALL**
>
> Restart your computer. A rocket will appear and travel up your screen. This
> indicates that the software has been installed correctly and acceleration
> is enabled.
>
> If the rocket does not travel up your screen and instead appears with a red
> circled line through it, there has been a problem installing the software.

### If there is no rocket, or it is crossed out

- **No rocket and no icon at all.** The `8•24 GC` control panel is not on the
  disk the Mac started from. Copying `341-0266_1.1.BIN` into the System Folder
  does nothing; see the table above.
- **Crossed out: the control panel is not in the Control Panels folder.**
  Loose in the System Folder, the startup extension still runs and draws its
  icon, but its driver cannot be opened (`OpenDriver(".GraphAccel")` fails
  with -21) and the rocket comes up behind the red circle-slash. Move the
  file into *System Folder ▸ Control Panels* and restart.
- **Crossed out: the control panel has been renamed.** System 7 finds it by
  name. The name is exactly `8•24 GC`: digit 8, a bullet (Option-8 on a Mac
  keyboard, MacRoman `$A5`), `24`, a space, `GC`. A hyphen or a period in
  place of the bullet — which is what a trip through another file system
  often leaves behind — is enough to cross the rocket out.
- **No card ROM is chosen.** Without `341-0266_1.1.BIN` under Machine ▸ 8•24 GC
  Card ROM… the IIfx runs OpenMac's plain frame-buffer card, and the control
  panel has no card to drive.
- **The wrong System.** The 7.0.1 software refuses System 6, and extensions
  are skipped altogether when the Mac starts with Shift held down.

Apple's read-me adds that acceleration can be turned off and on from the
control panel itself (Apple menu ▸ Control Panels ▸ 8•24 GC), and that the
change takes effect immediately, without a restart.

## What works

- Cold boots in both of the IIfx's addressing modes: 24-bit (the state a fresh
  PRAM leaves the machine in) and 32-bit. Both reach the same accelerated
  Finder desktop, pixel for pixel.
- Live depth switching from the Monitors control panel (verified for 256
  colors and Millions; the 4- and 16-color modes take the same path).
- Booting into a color depth: a depth chosen in Monitors is remembered
  across a restart and the accelerator installs and draws in it (256 colors
  and Millions both verified — the rocket climbs, the card runs, and the
  Millions desktop is pixel-identical to a software-QuickDraw rendering of
  the same screen). The red-X rocket a Millions boot used to show was the
  driver's own start-up memory test rejecting the emulated frame buffer; see
  item 9 of the story below.
- Window dragging, menus, and redraw of exposed content, all rendered by the
  card. Verified against a software-QuickDraw rendering of the same windows
  (a Shift-boot with the card's software disabled draws exactly what the
  accelerator draws).
- No unknown card accesses, no processor faults, and a live 1 kHz card
  heartbeat across every scripted headless run.

Not there yet: real-time speed. With the card busy the whole machine runs at
roughly three quarters of real time on the current host; see the status notes
on [[Macintosh IIfx]].

## The hardware, as modeled

Three physically distinct memories, one processor, one display engine, and a
NuBus interface, wired the way the declaration ROM and the card software
expect to find them.

| Am29000 address | What is there |
|---|---|
| `$02000000`–`$0200FFFF` | 64 KiB instruction SRAM. The card's kernel lives here; the host loads it through super-slot space, and it is also where the reset entry (`$02003000`) sits |
| `$42000000`–`$4200FFFF` | The same SRAM on the data side (bit 30 selects the data-space alias) |
| `$4C000000`–`$4C1FFFFF` | 2 MiB base DRAM: kernel data, the vector table (`[$4C000000]`, fetched vectors), page-cache tables, and the host/card IPC block at `$8C00` |
| `$4D000000`–`$4D7FFFFF` and `$9D000000`–`$9D7FFFFF` | 8 MiB expansion DRAM (the same SIMMs at two addresses; the `$9D` face is the card's own slot-9 super space looped back locally). GC QuickDraw's code, heap and register stack live here |
| `$41000000`–`$411FFFFF` | 2 MiB VRAM, directly on the processor bus — the rasterizers write pixels here |
| `$44000000`–`$440001FF` | MFB (memory/frame-buffer controller) registers: slot-ID sense lines, interrupt controls (`+$50`, `+$54`), the burst/cache-fill latch (`+$88`) |
| `$46000000` | The DRAM controller's region-accessibility mask (see the protocol section) |
| `$46C00000`–`$46C0000F` | The AC842 RAMDAC: CLUT address/data/control and the pixel-bus control byte |
| `$00000400`–`$07FFFFFF` | Macintosh memory, mastered over NuBus (the low 1 KiB is the card's vector store) |
| `$9C000000`+ | The card's own slot-9 super space: `$9C008C00` the IPC block, `$9C010000` the host-visible frame buffer aperture |
| `$F9000000`+ | Standard slot space, and `$F0800000`+ the Macintosh ROM alias GC QuickDraw reads QuickDraw structures through |

From the Macintosh side the card is slot `$9`: standard slot space
`$F9xxxxxx` (with the four 24-bit tag bits ignored, as Apple's card design
guide recommends) and super-slot space `$90000000`–`$9FFFFFFF`, whose
`+$0C000000` region is the frame buffer aperture and whose low 64 KiB is the
shared control window.

**Depth and the RAMDAC.** The driver's depth request becomes one AC842
pixel-bus control byte: `$80` = 1 bpp, `$88` = 2, `$90` = 4, `$98` = 8, `$9C` =
24-bit direct. Indexed modes scan out through the CLUT (the ROM programs
entries 0 and 1 for the 1-bit startup screen); direct mode stores the host's
xRGB longwords whole and the RAMDAC takes the low three bytes. VRAM is one
linear two-megabyte store in every depth: the aperture is an identity map of
it, the display base and stride are programmed in eight-byte units in every
mode (`$2000` → `$010000`, `$140` → 2560 bytes for direct color, exactly the
`rowBytes` QuickDraw publishes), and GC QuickDraw reaches a pixel through
`$9C01xxxx` and through the Am29000's `$41000000` window interchangeably.
The driver's start-up self test depends on this — see item 9 in the story
below.

**Absent memory.** Super-slot sockets with nothing behind them read open bus
(`$FF`), and the expansion window carries the DRAM controller's bank/region
mask; the card's kernel programs `[$46000000]` from its own copy and its Data
Access Exception handler reads that register back as a status word. In
practice no data access exception is ever expected: the handler's "swallow"
path is gated on a flag nothing sets, so a fault there is fatal and restarts
the kernel — which is exactly how one of the two core bugs below announced
itself.

## The software stack

Apple's 8•24 GC software is a System extension plus the driver and control
panel. At startup the driver:

1. loads the card kernel into instruction SRAM and GC QuickDraw into
   expansion DRAM through super-slot space, then releases the Am29000 at
   `$02003000`;
2. runs an **initialization conversation** through the IPC block at card DRAM
   `$8C00` (`$9C008C00` to the host): a type-1 configuration record whose
   argument's byte `$8C52` names the host's addressing mode (`$001` = 24-bit,
   `$201` = 32-bit), then commands `$12`, `$16`, `$14`, and in 24-bit mode 82
   `$13` records that upload the 24-bit → NuBus address map (start, target,
   length triples: RAM at 0, ROM at `$800000` → `$40800000`, slot 9 at
   `$900000` → `$F9000000`, …), then `$17` = **activate**, with the screen
   base (`$9204 = $9C010000`) and the GDevice pointer (`$920C`);
3. thereafter submits DrawMultiObject command streams (prologue ops `$6F $64
   $6B $6E $6A $6C $69 $68 $71 $73`, draw ops such as `$0005`/`$0067`/`$0006`,
   `$0008` = end) that the card's interpreter executes, with a Dekker-style
   port-record list in expansion DRAM (`$9D7FCF40`/`$44`/`$48`) and a
   ~1/frame heartbeat (semaphore selector `$08EE`) from the host's VBL task.

Command `$14`'s argument (9 in both modes) is a **region prune**: the card's
kernel service at `$02001260` clears that bit of its accessibility mask
`[$4C00643C]` and reprograms `[$46000000] = mask << 16`. GC QuickDraw's
port-record copier (`$9D7F4400`) tests the bit for the top nibble of every
Macintosh address it is asked to import before copying, so the host tells the
card which 256 MB regions it may master; the card never probes memory
itself. Card-side commands dispatch through a table at `[$9D7FADE0 + code*4]`
(`$14 → $9D7EF480`, `$17 → $9D7EF4C8`).

The card's kernel is a small paged system: a 64-entry hardware TLB backed by
a software page cache whose miss handlers (vectors 8–11) walk buckets at
`$4C002818` and refill instruction pages into SRAM through the MFB burst
latch; a register-stack spill/fill pair on vectors 40/41; a service dispatcher
on vector 42 (`table $4C002500`, `code − $B6`) and an allocator on 45; and a
1 kHz timer tick (`TMR = IE | $7530`, `TMC = 0`) that pets heartbeat counters
and kicks the scheduler.

## The two bugs that were the whole story

Both were in the [[CPU Am29000]] core, both were settled by the AMD user's
manuals, and both are covered by unit tests. See that page for the processor
semantics; this is the card-level view.

**1. Half-word loads.** GC QuickDraw's region-row merge (`$9D7BEA54`)
walks a QuickDraw region's inversion points as signed half-words and
terminates each row on the `$7FFF` sentinel. Its loads use the SB bit — on a
DW-enabled Am29000 that means *sign-extend* — but the core returned the
half-word broadcast into both halves of the register (`$7FFF7FFF`), so the
sentinel test never matched, the merge copied forever, and its output pointer
marched off the end of card memory into absent expansion banks. Every symptom
of the previous campaign — "phantom" DRAM accesses, the data-access-exception
storm, an inverse-color-table build that never completed, a desktop that was
never drawn — was this one comparison. The census made it unambiguous: GC
QuickDraw contains about 1300 half-word loads, 676 with SB set (signed shorts)
and 623 without (unsigned), and its stores never set SB at all; it is compiled
for the manual's semantics.

**2. The 24-bit activation.** The card's `$17` handler copies the port record
with `$9D7D2518 CALLI lr0,gr96 / $9D7D251C LOAD lr2,[lr7]` — the argument is
loaded in the delay slot. In the 24-bit boot that load happens to miss the
data TLB. The Am29000 reports a data TLB miss with PC1 = the *next*
instruction and leaves the access described in its channel registers for the
interrupt return to restart; the core left those registers stale, so the
handler mapped the page and returned to the callee — which ran with the
previous argument, 1. `$9D7F4400` then copied from address 1, the copy loop's
LOADM took an unaligned-access trap on an odd address, and the kernel's
fatal path (`$92`) restarted it. The host timed out waiting for the
activation, restarted the handshake, and the machine sat at "Welcome to
Macintosh" with the rocket forever. With the channel registers set, the
24-bit boot lands on the same desktop as the 32-bit one.

Two smaller findings landed with them: a `TMC` loaded with zero expires on
the next cycle (the kernel arms its heartbeat that way, and a 2²⁴-cycle
reading starved the tick), and the two-instruction refill after `IRET`
executes with interrupts held off (the kernel's deferred tick otherwise
pre-empts the refill forever).

## How it was brought up

For readers who want the story rather than the reference: the card went from
"the ROM sees a slot" to "the accelerator draws the Finder" in roughly this
order, and each step's evidence is in the ledger.

1. **Presence.** The declaration ROM had to be served byte-perfect through
   standard and super-slot space, its primary init had to find 8 MB of
   expansion DRAM (its probe compares locations 4 MB apart) and a display, and
   its 1-bit startup screen had to come up on the RAMDAC — the plain
   "Welcome to Macintosh" without any acceleration.
2. **A processor.** The Am29000 interpreter was adapted from MAME's core and
   given Harvard callbacks so MFB could present the card's real memories.
   The kernel's first surprises were the vector-fetch signal (a distinct bus
   cycle that selects a small MFB vector store, not data SRAM), the burst
   latch through which the kernel refills instruction pages into SRAM, and
   the `$9D` face of expansion DRAM (the card's own super space looped back).
3. **The protocol.** With the kernel alive, the host's initialization
   conversation was mapped by watching the IPC block: configuration, `$12`,
   the 82-record 24-bit address map, `$16`, `$14`, `$17`. The activation ran
   deep — GDevice and PixMap imports byte-perfect, PQDAlloc's buffer with its
   authentic 344-step back-off — and then nothing was drawn.
4. **The importer.** The first accelerated pixels (a menu bar, 1924 VRAM
   bytes) appeared once GC QuickDraw's rectangle importer could copy
   half-words: it does `LOAD → EXHW → INHW → STORE`, and the core's byte
   pointer had never been latched. That fix over-reached into a "broadcast"
   load model that satisfied the importer and broke every direct consumer,
   and a season of chasing "unknown data addresses" of the `$04040404` and
   `$A183CFxx` shapes followed until loads and stores were split by lane.
5. **A card fault.** With drawing partly alive, a depth switch — or a disk
   whose System file remembered a color depth — killed the card: it called
   through the `$80000000` "no callback registered" sentinel. The trail led
   through the register-stack spill/fill machinery to a fill assert in a
   return's delay slot that lost the same-cycle race against the branch
   target's TLB miss; dispatch priority fixed it and, unexpectedly, unwedged
   the 24-bit boot's "park" as well — the card was now running its work loop
   in both modes, and every path converged on one loop that never ended.
6. **The merge.** That loop was the region-row merge, and the first-phantom
   -access instrument caught it writing past the end of DRAM. Its terminator
   was a half-word compared against `$7FFF`; the AMD manuals said what an SB
   load returns; the census of GC QuickDraw's own loads said the same; the
   broadcast model went, the merge terminated, and the desktop drew — in
   32-bit mode, from a clean disk and from the "poisoned" one alike.
7. **24-bit.** The last failure was re-traced from scratch with the flight
   recorder: not a park but a panic, a few hundred instructions after a
   delay-slot argument load missed the TLB. The channel-register restart made the two
   addressing modes end on the same desktop.
8. **Color.** With the core right, the Monitors control panel simply worked
   live: 256 colors and Millions on the running desktop. The one thing that
   looked wrong — the Control Panels window's lavender background and gray
   icon slots — was checked against a software-QuickDraw rendering of the
   same window and turned out to be System 7.1's own drawing.
9. **The red-X rocket.** A restart into Millions came back up in color, but
   with the extension's rocket drawn behind a red circle-slash — the INIT's
   failure mark — and the card's counters showed why the desktop still
   looked right: the Am29000 had never been released, so System 7 was
   drawing with software QuickDraw on a plain 24-bit frame buffer. A 256-color
   restart, run alongside as a control, was fine. The failure was located by
   reading Apple's software rather than guessing: the `8•24 GC` control panel
   file was pulled off the disk and its INIT and `.GraphAccel` driver
   disassembled. The INIT is a thin shell — open the driver, ask it whether
   card 0 exists (`Control 99`), read the card's error code (`Status 21`) and
   flags (`Status 5`), then `Control 13` to activate — and the driver's Open
   routine, before anything else, runs a **hardware self test**: it writes
   `~offset` at every 256 bytes through the first 128 KiB of super-slot
   space (exactly 64 KiB must read back — the instruction SRAM), then walks
   ones through all 32 bits of a longword at the bottom and at the very top of
   the frame-buffer aperture, `$9C1FFFF0`, and records error **-10006, "A
   hardware error has been detected on the card"** if any bit fails to come
   back (its `STR#` lists every code: -10001 System 7 required, -10002 no
   32-Bit QuickDraw, -10003 no display, -10004 under 3 MB, -10005 card not
   installed, -10006 hardware error, -10008 DRAM expansion, -10012 68040,
   -10021/-10022 resource and driver errors). Under our model the direct-color
   aperture packed each xRGB longword into three physical bytes and the X
   lane read back as zero, so on a boot where the card was already in 24-bit
   mode when the driver probed, bits 24–31 never returned. Reading the
   INIT's own copy of the code out of a checkpoint taken right after its
   `Status 21` confirmed the value: `$FFFFD8EA`. VRAM is now the linear store
   described above; the Millions boot's rocket climbs, the card runs, and
   the accelerated 24-bit desktop differs from the software one by nothing
   but the cursor.

The lesson the whole campaign taught, three times, is the methodology
page's: "the ROM appears to be sending garbage" means the model is wrong.
The card software never misbehaved; twice it was the processor underneath
it, once the memory around it.

## What was checked, and how

Everything above was established headless with the IIfx trace tool (see
[[Debugging and Tooling]]): a per-instruction flight recorder on the Am29000,
a "first phantom access" trail (call trace plus registers at the first write
past populated DRAM), writes-only address taps with instruction stamps, a
VRAM-byte watch that names the routine writing a given pixel, a trap watch
that prints the Device Manager parameter block of every `_Open`/`_Control`/
`_Status` (which is how the INIT's conversation with its driver was read),
and closed-loop mouse scripting that clicks the Monitors control panel and
drags windows. Boots are deterministic, so every claim above is a hash: the
24-bit cold boot, the 32-bit boot and a boot from a disk that used to crash
the card all end at framebuffer `D30FBE2BDFFBECC6`; a restart into 256
colors ends at `85A1201989C6D35D`.

Provenance for the load-bearing facts on this page is in the
[[Clean-Room Receipts]] ledger. The Am29000 interpreter itself is adapted from
MAME's BSD-licensed core — see the note on [[CPU Am29000]] and in
[[Clean-Room Methodology]].
