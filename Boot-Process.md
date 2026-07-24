# Boot Process

From power-on to a usable Finder desktop, the Macintosh Classic's ROM runs the same fixed sequence whether it's about to boot from a floppy, a SCSI hard disk, or (a Classic-specific feature) its own built-in ROM disk. This page walks that sequence in the order the ROM executes it. For the hardware underpinning each step, see [[Architecture]]; for the hard disk case specifically, see [[SCSI Hard Disk]].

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

---
*Provenance for this page's reverse-engineered facts is recorded in the [[Clean-Room Receipts]] ledger.*
