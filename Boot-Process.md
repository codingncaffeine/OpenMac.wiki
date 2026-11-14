# Boot Process

From power-on to a usable Finder desktop, the Macintosh Classic's ROM runs the same fixed sequence whether it's about to boot from a floppy, a SCSI hard disk, or (a Classic-specific feature) its own built-in ROM disk. This page walks that sequence in the order the ROM executes it. For the hardware underpinning each step, see [[Architecture]]; for the hard disk case specifically, see [[SCSI Hard Disk]].

The [[Quadra 650]]'s ROM follows the same shape — overlay, RAM test, boot-device scan, driver load, System — on very different hardware. The last section on this page covers what is different there.

## Power-On: The Boot Overlay

At reset, the 68000 needs its initial stack pointer and program counter from address 0 — but address 0 is normally RAM, which powers up with undefined contents. Real Macintosh hardware solves this with a boot overlay: a latch that, while set, mirrors the ROM read-only across the low part of the address space (so the reset vectors are read from ROM instead of uninitialized RAM), while writes still reach the real RAM underneath.

The detail that matters for emulation is that this latch only ever goes one way. It is set by power-on reset, cleared the first time the ROM itself drives a specific VIA output pin (port A, bit 4) low — and once cleared, nothing sets it back, including the 68000 `RESET` instruction, and including the ROM driving that same pin high again later for an unrelated purpose. An early model that treated the overlay as a simple "mirrors whatever the pin currently reads" toggle corrupted low memory the moment the ROM reused that pin, producing bad jumps that took real effort to trace back to the overlay. Modeling it as a proper one-way latch fixed it. Full detail on the memory map this overlay affects is on the [[Memory Map and Overlay]] page.

## The RAM Test

Immediately after the overlay clears, the ROM sizes and tests RAM, writing and reading back a pattern across the low addresses (visible on screen as a diagonal test pattern while it runs). This step reads and writes across a wide span of low memory that later becomes home to the OS's own low-memory globals, drive queues, and unit table — any code that intercepts reads in that range for its own purposes has to be careful not to disturb the RAM test's own pattern, or the test concludes the machine has less memory than it actually does.

## Boot Device Selection

Once RAM checks out and the core chipset (VIA, ADB, video) is initialized, the ROM searches for a device to boot from. The low-memory `BootDrive` global (`$0210`) holds `$FFFF` while the search is in progress; a device becomes the boot device by writing its drive number there. Three sources are relevant here:

- **A floppy disk**, if one is present.
- **The ROM's own built-in disk** ("EDisk" — a complete bootable System carried inside the ROM image itself), available only when the documented Cmd-Opt-X-O startup key combination is held, or when the Classic-specific sense condition described below is met.
- **A SCSI hard disk** — see [[SCSI Hard Disk]].

If nothing is found, the ROM parks at the familiar flashing-disk-icon screen.

## The Floppy Path: A High-Level .Sony Replacement

Rather than emulating the IWM controller's GCR bit-stream encoding and physical head-stepping — the level of detail a fully hardware-accurate floppy implementation would need — OpenMac intercepts the ROM's own `.Sony` disk driver at its Open, Prime, Control, and Status entry points and services a raw disk image directly. This is the same high-level approach mature Mac emulators take for floppy support, and it comes with a genuine practical benefit: because reads and writes go through a byte-offset/byte-length interface rather than a physically-encoded track format, image size isn't tied to a real floppy's physical geometry, so images larger than an original 400K/800K floppy work without any special-casing.

Finding the driver to intercept is itself a small piece of reverse engineering: the ROM's `.Sony` `DRVR` resource is located by scanning the ROM image for its Pascal name (`".Sony"`) and checking that the header 18 bytes before the name has four small, in-range routine offsets — that combination reliably distinguishes the actual driver header from incidental matches of the same name string elsewhere in the ROM.

A minimal model of the IWM chip still sits underneath, because the ROM checks a handful of its status lines before it will even attempt to open the driver: whether a disk is physically present (`CSTIN`), write-protect, and a mode-register readback the ROM's own warm-up loop insists on seeing echoed back correctly before it proceeds.

Two Device Manager details had to be gotten right for the driver replacement to work at all:

- **Asynchronous completion.** Prime, Control, and Status must complete by jumping through the low-memory `jIODone` vector rather than simply returning — a driver that just returns leaves the request marked permanently in-progress, and the next queued request never gets serviced. (See [[SCSI Hard Disk]] for the fuller version of this same contract, discovered again independently there, including the exact ROM addresses involved.)
- **Post-boot disk swaps** are noticed by the ROM through the drive's disk-in-place sense line and status flags, which it polls — not through the event manager watching for a bare inserted-disk event on its own. A swap has to look, to the running System, like the old disk actually left and a new one arrived: flag the drive empty, then a short time later flag a disk present again and post a disk-inserted event, rather than silently swapping the backing image underneath the System.

## Forcing the ROM Disk (Cmd-Opt-X-O)

The Macintosh Classic's ROM contains a complete, bootable System 6.0.3 — normally a recovery/factory-test feature, invoked by holding **Command-Option-X-O** at startup. Getting this path to fire turned out to require satisfying two independent, unrelated conditions the ROM checks before it will even look at the disk:

1. **A hardware sense line must read low.** The startup code makes VIA port A bit 3 an input and checks it; if it reads low, the ROM latches a flag (`$0CB3 = $0B`) that arms the internal-disk boot path. The gate later in the boot sequence is a simple compare-and-branch against that latched flag. On real Classic hardware this line reflects a jumper/switch condition; OpenMac drives it low exactly when the ROM disk is being explicitly forced, or while the Cmd-Opt-X-O combination is physically held.
2. **The KeyMap must show the exact Cmd-Opt-X-O bit pattern** at the specific point in startup where the ROM samples it.

Both conditions have to hold at once, and — this took some iteration to get right — the key combination has to be released again once a boot device has actually been chosen (`BootDrive` leaving `$FFFF`) and before the Finder finishes loading, or the still-held Command-Option reads to the loading Finder as a "rebuild the desktop" request instead of a startup key combination.

Once armed, the ROM's own internal disk driver (identified the same way the floppy driver is — by scanning the ROM for its signature, in this case the literal string "EDisk") adds itself as a drive, and boot proceeds exactly as it would from any other device, except every block it reads comes straight out of the ROM image itself.

## Mouse and Keyboard During Boot

Getting a mouse click or a keystroke to arrive safely *while the machine is still booting* — rather than only once the desktop is idle and waiting — needed its own pair of fixes in the ADB transceiver, both around state transitions rather than the wire protocol itself:

- The ADB interrupt line must stay high through an entire data transfer; pulling it low mid-response is read by the ROM's ADB manager as an unsolicited device event and wedges the boot.
- After the periodic idle wake used to keep the ROM's autopoll cycling (see [[Architecture]]), the ROM reads pending data without re-issuing a command, so gating the shift on a transaction being formally "open" stalled forever waiting for a command that was never coming.

Both are described in full on the [[ADB]] page; they matter here because they are specifically what makes it safe to hand control to the mouse or keyboard *during* the boot sequence rather than only after it settles at the desktop.

## The Quadra's boot, and where it differs

The [[Quadra 650]] runs the same shape of sequence, but four steps behave
differently enough to be worth naming.

**Sizing.** The RAM test is long — a machine with 136 MB fitted spends about
twelve seconds in it — and it depends on unpopulated space **bus-erroring**
rather than reading back as zero. `MemTop` afterwards is the fastest single
check of which addressing mode the machine came up in: in 24-bit mode it stops
at 8 MB whatever is fitted, in 32-bit mode it reads the full amount.

**Boot-device scan.** The ROM walks the SCSI bus, reads the partition map,
verifies the driver partition's checksum, loads the driver, and calls its
installer — exactly as on the Classic, and using the same hand-assembled driver
described on [[SCSI Hard Disk]]. This is the step where the driver builds its own
Device Control Entry and unit-table slot, and therefore the step where anything
wrong with that slot surfaces immediately.

**Timing rules for anything the machine injects.** Four, each learned from a
failure:

1. Claim the driver's Prime **the frame the boot scan installs it**. Later than
   that and the System's own startup mount has already failed and written the
   volume off.
2. Mount before the first application is launched. An application builds its
   disk list *at launch*, so a volume mounted eight seconds in never appears
   however correct it is.
3. Never inject a trap into a running application carelessly. Posting into the
   installer cost it its window and hung it on a watch cursor — and the fact
   that a boot with no hard disk stayed healthy is what identified it.
4. Never run a trap where a clock tick happened to fall. A mount, an unmount or
   a flush allocates memory and calls the File Manager, which a Macintosh
   allows from a program's own level only. A mount put in at a fixed frame on
   the Classic landed in a block move inside a heap compaction, walked the
   half-moved heap for good and left the machine on an empty desktop.

So the work is noted and the CPU is asked to stop **in front of the guest's
next event call** — `_GetNextEvent`, `_WaitNextEvent`, `_EventAvail`,
`_SystemTask`, met with interrupts open — which is where a real machine mounts
an inserted disk. Until the first application is launched a startup makes no
event calls, and the Resource Manager's reads serve instead: they are what a
startup is made of, and their caller expects memory to move. The periodic work
(mounts, the CD driver, a staged eject) is offered once a second; an unmount
the front end asks for is carried out at the next such call and answered when
the front end asks again; the flush before a disk image is written out runs the
guest on to the next call, and falls back to where the guest stands only when
it makes none.

At that call the old checks still apply: not inside our own driver hook, the
File Manager's queue initialised and its busy flag clear, a **live
volume-control-block queue** rather than a frame count, and the volume not
already mounted.

**A restart the guest starts itself** (Special > Restart) is a new startup:
the CPU arrives at the ROM's entry, and everything the machine learned about
the last one is void from there — the drivers it hooked, the driver it
installed, the parameter block it kept in the System heap — and the second
disk is mounted afresh for the new System.

**Failure looks like this.** When the ROM gives up it drops the display to
1bpp, draws its error code, masks interrupts to level 7, and plays the
four-voice chime described on [[Apple Sound Chip]]. Seeing the CPU in that synth
loop is not itself diagnostic — the startup chime uses the same code. The things
that distinguish a dead machine are a frozen tick count, interrupts at level 7,
and low memory still uninitialised.

## The IIfx's boot, and the card's

The [[Macintosh IIfx]] follows the Quadra's shape — a long destructive RAM
test first (128 MB takes about 35 seconds of machine time), then the
Toolbox — with the addressing mode read from PRAM byte `$8A` (`$00` = 24-bit,
the state a fresh battery leaves you in; `$05` = 32-bit, what the Memory
control panel writes). What is new is that with Apple's 8•24 GC software
installed the *display* boots too:

1. The declaration ROM's primary init sizes the card's expansion DRAM by
   writing through the super-slot aperture and comparing locations 4 MB
   apart, and brings the AC842 up at 1 bit per pixel with CLUT entries 0 and 1
   programmed — this is the screen the "Welcome to Macintosh" box appears on.
2. The 8•24 GC extension loads the card's kernel into its instruction SRAM and
   GC QuickDraw into its DRAM, releases the [[CPU Am29000]], and runs the
   initialization conversation described on [[Display Card 8-24 GC]] —
   configuration, the 24-bit address map when the machine is in 24-bit mode,
   the region prune, and the activation that hands QuickDraw over. Its startup
   icon, the rocket, climbs the left edge of the screen while it does so.
3. From then on every QuickDraw call the Finder makes is a command stream to
   the card; the desktop that appears is drawn by the Am29000. A depth chosen
   in the Monitors control panel is remembered in the System file's `scrn`
   resource; the display comes back up in it on the next boot and the
   accelerator installs in that depth (the driver's Open first runs a
   hardware self test of the card's memories — the reason a Millions boot
   once drew the rocket with a red X; see [[Display Card 8-24 GC]]).

A boot in which the rocket climbs but the "Welcome" box never gives way to a
desktop was, for a long time, the 24-bit signature: the card's activation was
panicking and restarting every round (see [[CPU Am29000]]). Both addressing
modes now end on the same desktop.

## The SE/30's boot

The Macintosh SE/30 ([[Macintosh SE30]]) runs the ROM it shares with the
Macintosh II, IIx and IIcx, and its start has the Classic's shape with these
differences:

- **Which machine first.** Before anything else the ROM reads two lines, one on
  each VIA, and looks the pair up in a four-byte table: that is how one ROM
  knows it is in an SE/30.
- **The overlay** comes off when the ROM makes VIA1 port A bit 4 an output with
  its latch at 0.
- **Sizing, then a short test.** The ROM finds the two banks by setting the
  RAM-size bits and probing, then tests the first 8 MB only: about 5 seconds of
  machine time with 4 MB and about 9 with 8 MB or more, however much is fitted.
  64 MB in bank A alone fails the ROM's fifth start-up test, as on a real
  machine.
- **The clock falls behind.** The ROM reads the clock chip part-way through
  that test and runs the rest with interrupts off, so the System's clock starts
  a few seconds behind the chip and stays there.
- **The screen** has no controller. The ROM finds a video ROM in slot `$E` and
  the driver in it turns the picture on; without the original file OpenMac
  supplies its own, which answers every call the same way.
- **The floppy** is worked by the ROM's own driver through the SWIM chip, in
  both of the chip's modes; nothing is intercepted.
- **System 7.1 with the 32-Bit System Enabler starts twice.** About a second in,
  the Enabler calls the ROM's start-up routines again from RAM and has the
  System built a second time on a new heap, without a restart.

---
*Provenance for this page's reverse-engineered facts is recorded in the [[Clean-Room Receipts]] ledger.*
