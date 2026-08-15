# Clean-Room Methodology

OpenMac's core promise is that nothing in it was copied from another emulator's source code. Every subsystem — down to individual register bits and specific ROM addresses — was derived from public technical documentation and from directly observing the real Macintosh ROM's own behavior, then implemented independently. This page describes what that discipline means in practice, the source hierarchy that enforces it, and why it was worth the extra effort.

**One licensed exception, stated up front.** The Am29000 instruction interpreter that runs the [[Display Card 8-24 GC]]'s processor is adapted from MAME's portable Am29000 core, which is BSD-3-Clause licensed (copyright Philip Bennett) and is retained under that license with attribution — the repository's `THIRD-PARTY-NOTICES.md` and README say so. That is code reuse under a permissive license, not clean-room reimplementation, and this wiki does not pretend otherwise. Everything around it — the card's memories, MFB/RDNC/RAMDAC model and address map, the host↔card protocol, the reading of Apple's card-side software, and the corrections to the interpreter itself — was done clean-room from the AMD user's manuals and the card software's own behavior; see [[CPU Am29000]] for exactly where the line falls.

## What "Clean Room" Means Here

A traditional clean-room reimplementation splits work across two isolated teams: one writes a functional specification by studying the original system (through documentation and black-box observation only), and the other implements against that specification having never seen the original's source. OpenMac's process enforces the same separation by discipline rather than by organizational isolation: the specification-gathering step and the implementation step are kept deliberately distinct, and the only things allowed to cross that boundary are facts about *behavior* — what a register reads back as, what address a routine lives at, what byte sequence a driver must produce — never source code, and the only references consulted are either primary public documentation or the ROM itself, never another emulator's implementation.

## The Source Ladder

In order of how directly a fact may be used:

1. **The Apple ROM itself** — user-dumped and user-supplied, and never committed, packaged, or redistributed with OpenMac. Studied only through disassembly and black-box observation (what does this address do when the machine actually runs?), the same way an engineer without a datasheet would study an unfamiliar chip.
2. **Public technical documentation** — *Inside Macintosh* (Devices, Files, and related volumes), the *Guide to the Macintosh Family Hardware* (2nd edition), the Motorola *M68000 Programmer's Reference Manual* and *User's Manual*, the Rockwell R6522 (VIA) datasheet, the Zilog Z8530 SCC/ESCC user manual, the NCR 5380 design manual, the SWIM chip reference, the Macintosh Classic developer note, and — for the 8•24 GC — the AMD *Am29000 User's Manual* (1987) and *Am29030 User's Manual* (1993) as preserved by Bitsavers, plus Apple's NuBus card design guidance. These are the primary sources for register layouts, bus timing, and documented protocol behavior. Apple's card-side software for the 8•24 GC (the kernel and GC QuickDraw the driver loads onto the card) is user-supplied and studied exactly as the ROM is: by disassembly and observation, never redistributed.
3. **A conformance test suite** — the SingleStepTests 680x0 JSON suite, used to validate the 68000 interpreter's instruction semantics and cycle counts against a known-correct reference before any hardware was wired to it.
4. **Behavioral references, read but never transcribed** — other emulators (Mini vMac, Basilisk II, PCE, MAME, Snow), consulted only when the ROM's observed behavior didn't match what the documentation predicted, and only to answer a narrow behavioral question: does real hardware pulse this line mid-transfer? does a real ADB manager re-poll after going idle? The answer is reimplemented from scratch against the ROM's own behavior; no code is ever copied or adapted line-for-line. This is the same relationship a clean-room reimplementation has with an original hardware manual: read to understand, never to copy.

## The Receipts Discipline

Every non-obvious hardware fact in this wiki is tied to a specific, checkable observation, not an assumption; those facts are collected, with their sources and how each was confirmed, in the [[Clean-Room Receipts]] ledger — a single auditable table, so the clean-room claim can be checked at a glance rather than reconstructed from fifteen subsystem pages. In practice the discipline meant:

- **Verified ROM addresses, not approximate regions.** The disk-driver checksum routine, for instance, is not "somewhere in the boot path" — it is `$40427C`, confirmed by disassembling the routine and matching its behavior against a constructed test case (see [[SCSI Hard Disk]]).
- **Register conventions confirmed by the ROM's own access pattern, not just the datasheet.** The NCR 5380's arbitration-in-progress bit was confirmed by watching the ROM's self-test poll it and take the success path only once the model set it correctly.
- **Marker-and-dump verification, not "it looks right on screen."** Probe code that writes a known byte to a known address, checked with the debugger's memory dump, confirmed that hand-assembled code paths neither a boot trace nor a screen capture could show were actually reached. See [[Debugging and Tooling]].
- **Headless, repeatable tests for every phase.** A change was not considered done until a trace run demonstrated the specific behavior it targeted, with no regression to any previously-working boot path — floppy boot, ROM-disk boot, and SCSI boot were all re-checked after every subsequent change.

## Why It Matters

Three reasons, in order of how much they mattered day to day:

1. **License hygiene.** Nothing GPL'd, nothing lifted from a proprietary SDK, nothing that could contaminate OpenMac's own licensing later. The only Apple intellectual property involved is the ROM image itself, which is the user's own dump and is never distributed with the project.
2. **It's a genuine engineering result, not a port.** A SCSI stack that mounts a real HFS volume by getting a real, unmodified ROM to run its own unmodified boot code against an emulated bus is a much stronger claim than "reads and writes a disk image" — every layer, from the controller's register semantics up through the disk's own driver, had to be independently correct for that to work.
3. **It produces documentation as a byproduct.** Because every fact has to be re-derived and written down to be trusted, the project ends up with an accurate technical record of how the real hardware and ROM behave. This wiki is largely that record, organized for reading rather than for debugging.

## How It Was Maintained

Each subsystem was worked as a small number of independently-testable phases, in order, with a plan tracked in writing before implementation started. A phase wasn't called done until a headless trace run demonstrated the specific behavior targeted — not "the screen looks right," which is necessary but not sufficient, since a wedged or partially-working machine can still paint a plausible-looking frame.

When the ROM's behavior didn't match the current model — the recurring pattern being "the ROM appears to be sending garbage" or "the ROM isn't doing the thing the documentation implies it should" — the default assumption was that the *model* was wrong, not the ROM: real hardware doesn't send garbage. That assumption held every time it was tested, most dramatically during the SCSI bring-up, where an apparently-garbled command the target latched turned out to be a bus-handshake bug on OpenMac's own side, not the ROM misbehaving. See [[SCSI Hard Disk]] for that story in full.
