# Clean-Room Receipts

This page is the project's **provenance ledger**: one auditable list of the load-bearing facts OpenMac's implementation rests on, each tied to *where it came from* and *how it was confirmed correct*. It exists so the clean-room claim — that every subsystem was derived from public documentation and the ROM's own observed behavior, never copied from another emulator — can be checked at a glance instead of reconstructed by reading all fifteen subsystem pages.

**Division of labor:** this ledger carries the *provenance* (source + verification); the subsystem pages carry the *explanation* (what the fact means and how the code uses it). Every row links to the page that explains it, and nothing is explained twice. When a subsystem page and this ledger ever disagree, that disagreement is itself the bug — as happened once when the [[Sound]] page's buffer-select and volume law drifted from the fixed code while the ledger row below stayed correct.

**Source tiers** are the [[Clean-Room Methodology]] page's Source Ladder, used verbatim:

1. **ROM** — the Apple ROM itself, studied only by disassembly and black-box observation (never redistributed).
2. **Doc** — primary public documentation: *Inside Macintosh*, the *Guide to the Macintosh Family Hardware* (GMFH), the Motorola / Rockwell / Zilog / NCR datasheets, the SWIM reference, the Classic developer note.
3. **Suite** — the SingleStepTests 680x0 conformance suite.
4. **Behavioral (read, never copied)** — another emulator's *observed behavior*, consulted only to answer a narrow "does real hardware do X?" question and then reimplemented from scratch. These rows name the emulator whose behavior was read.

This is the marquee list, not every micro-fact; the subsystem pages hold the long tail. The two clearest illustrations of the discipline are the SCSI `/REQ`-during-`/ACK` row and the sound-page row — in both, the model was wrong and the ROM was right.

## CPU & Memory

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| The group-0 (address-error) exception pushes a 14-byte frame; the status word's low 5 bits carry function codes 1/2/5/6, and exception entry is 50 cycles. | Doc (M68000 PRM) + Suite | SST state accuracy 100%; the 50-cycle entry is cycle-exact against the suite | [[CPU 68000]] |
| The boot overlay is a **one-way latch**: the ROM's first PA4-low clears it, and nothing re-arms it but a power-on reset — not even the 68000 `RESET` instruction. | ROM | Modeling it as a live "mirror whatever PA4 reads" toggle corrupted low memory the moment the ROM drove PA4 high for an unrelated purpose, producing bad jumps traced back to the overlay | [[Memory Map and Overlay]], [[Boot Process]] |
| All machine interrupts funnel through the VIA at autovector **level 1**; the 68000's other levels (SCC = 2, NMI = 7) are unused by this model. | Doc (GMFH) + ROM | `setIrqLevel(via_->irqAsserted() ? 1 : 0)` is the only interrupt driver; the SCC stub and the SCSI controller never assert | [[CPU 68000]], [[VIA 6522]] |

## VIA, ADB & RTC

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| A completed external VIA shift raises **both** the SR flag (IFR `0x04`) and the CB1 flag (IFR `0x10`), not SR alone. | Behavioral (Mini vMac) + ROM | With only SR set, the ROM's ADB manager read a normal poll completion as an error and reset the bus | [[VIA 6522]], [[ADB]] |
| ADB `/INT` is held high through an entire two-byte Talk response and never pulses between the bytes. | ROM | A mid-response low is read by the ROM's ADB ISR as unsolicited data arriving out of turn, and wedges the boot | [[ADB]], [[Boot Process]] |
| The pending-shift clock must fire for any non-idle ADB state, not only while a command transaction is formally "open." | Behavioral (Mini vMac `ADB_DoNewState`) + ROM | After the idle wake re-stages data, the ROM reads it without re-issuing a command; gating on "open" left the state machine spinning forever | [[ADB]] |
| Both devices need SRQ: whichever of mouse/keyboard the ROM is *not* polling asserts it to be found. | Doc + ROM | ROM-disk boot autopolls only the keyboard (mouse SRQ needed to move the cursor); floppy boot autopolls only the mouse (keyboard SRQ needed to register keys) | [[ADB]] |
| The RTC/PRAM is bit-banged over three VIA PB lines: MSB-first, sampled on the rising clock, only while `/Enable` is low; deselecting resets the protocol state but never the clock value or PRAM. | Doc (GMFH) | Matches battery-backed hardware that keeps time and settings across a warm reset | [[RTC and PRAM]] |

## Video & Sound

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| The **sound** buffer pages on VIA **PA3** (`vSndPg2`), independent of the **video** buffer's **PA6** (`vPage2`). | Doc (GMFH) + observed regression | Tying the sound fetch to the video page (`screenAlt_`) made any title that double-buffers by flipping PA6 every frame — Dark Castle, for one — drag the sound read to the unwritten alternate buffer and garble the audio | [[Sound]], [[VIA 6522]] |
| Sound is one PWM sample per scanline (the high byte of each buffer word), scaled by a **reciprocal** `1/(8 − vol)` volume law. | Doc (GMFH) + Behavioral (Mini vMac SNDEMDEV) | A linear `(raw − 0x80) · vol / 7` law muted volume 0 outright; the reciprocal law keeps volume 0 quiet-but-audible and matches the real output | [[Sound]] |
| The framebuffer is 512×342×1bpp in main RAM; base = top-of-RAM − `0x5900` (− `0xD900` for the PA6 alternate page), `1` = black. | ROM | Matches the ROM's own `ScrnBase` once the boot overlay and RAM sizing are correct | [[Video]] |
| A frame is 370 lines × 352 cycles = 130,240 cycles → **60.15 Hz**. | Doc (GMFH) | Matches the real Macintosh Classic's vertical refresh | [[Video]] |

## Disk, SCSI & Boot

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| The per-byte SCSI handshake requires `/REQ` to **drop while `/ACK` is held**. | Doc (NCR 5380) + ROM | Leaving `/REQ` asserted made the ROM's own send loop spin; interrupts then corrupted the in-flight CDB, and the target latched `08 EE EE EE EE EE` where the ROM had built a valid `08 00 00 00 01 00` READ(6). One conditional fixed it and the real command arrived intact | [[SCSI Hard Disk]] |
| Device Manager I/O completes through the low-memory `jIODone` vector (`$08FC` → `$402E06`), **not** a plain `RTS`; at `$402F28` the ROM branches around writing `ioResult` itself. | ROM (undocumented) | A driver that just returns leaves `ioResult = 1` (`ioInProgress`) forever, and whatever called `_Read`/`_Write` (here, the File Manager mounting the volume) waits indefinitely | [[SCSI Hard Disk]], [[Disk IWM and Sony]] |
| ROM-disk boot arms on two independent gates: VIA **PA3 reads low** → `$0CB3 = $0B` (checked at `$43F82A`), **and** the Cmd-Opt-X-O KeyMap pattern at `$43F8E6`. | ROM | Satisfying both boots the ROM's built-in System 6.0.3 to the Finder; either alone lands on the flashing-`?` screen | [[Boot Process]] |
| The `.Sony` `DRVR` is located by scanning for the `".Sony"` Pascal name with four small in-range routine offsets 18 bytes ahead of it. | ROM | The offset check distinguishes the real driver header from incidental matches of the string elsewhere in the ROM | [[Disk IWM and Sony]] |
| The NCR 5380 sits at base `$5FF000` (aliased `$580000`–`$5FFFFF`), register `(addr >> 4) & 7`, several registers meaning different things on read vs. write. | Doc (NCR 5380) + ROM | The ROM's own SCSI self-test took its success path only once the register semantics matched | [[SCSI Hard Disk]] |
| The Apple driver-partition checksum at `$40427C` is a rotate-add over `pmBootSize` bytes with an all-cancel result mapped `0 → 0xFFFF`. | ROM | `driverChecksum()` reproduces it bit-for-bit, so an image OpenMac writes always validates against the ROM's check | [[SCSI Hard Disk]] |
| The `Apple_Driver43` partition must carry `pmBootChecksum` but must **not** set the `kPartBootable` (`0x08`) status flag. | ROM | With the bootable flag set, the ROM tries to *boot* the partition — jumps into it as startup code — and crashes, instead of merely installing its driver | [[SCSI Hard Disk]] |
| A unit-table slot is a **Handle** — a master-pointer cell whose contents are the DCE pointer — not a raw DCE pointer. | ROM | Calling the ROM's own `_DrvrInstall` reported success but left the slot empty (`dumpUnitTable`); building the handle by hand unblocked the mount | [[SCSI Hard Disk]] |
| ⚠ **Corrected 2026-08-07.** That master pointer must go in **unflagged**. The earlier form of this row said the cell is flagged `0x80000000` to mark the Handle locked, and the driver did exactly that. The lock bit really does live in a master pointer's high byte — **but only in 24-bit mode**, where the MMU folds high bits away; in 32-bit mode a master pointer carries no flags and the address reaches the bus. | Doc (Inside Macintosh: Memory) + ROM | With 32-bit addressing on, the ROM's first `IODone` fetched the flagged pointer back out of the unit table and addressed `$8000DDE4`, which nothing answers — boot failure before a block of the System was read. Unflagged, both addressing modes boot, and the 24-bit regression is exact | [[Quadra 650]], [[SCSI Hard Disk]] |
| `SCSIRead` / `SCSIWrite` take the Transfer Instruction Block's address as a **stack argument** pushed just before the selector word. | ROM | Omitting the push faulted `vec=3 (address error) at $00A6AE, A1=1` — the `1` in `A1` gave away a dereferenced integer instead of a pointer | [[SCSI Hard Disk]] |

## Quadra 650

| Fact | Source | How it was confirmed | Explained on |
|---|---|---|---|
| The machine-ID strap on VIA1 port A reads `$52` (PA6\|PA4\|PA1) for a Quadra 650. | Doc (developer note) + ROM | Gestalt answers machine type 36 with the right processor, FPU and MMU, and System 7.5 loads with no System Enabler | [[Quadra 650]] |
| Pseudo-DMA access while the chip is **not** asserting DRQ is a genuine 68k bus error — the fault *is* the not-ready handshake. | Doc + Behavioral (Linux `mac_esp`, NetBSD `esp`, read never copied) | Both drivers structure their whole transfer loops around catching it; a port that always succeeds inverts the SCSI Manager's bookkeeping and the transaction never completes | [[SCSI 53C96]] |
| The 53C96's **FIFO-flags register mirrors the sequence step** in its top three bits, and the SCSI Manager judges a selection by that register rather than the interrupt-status one. Some commands (`$44`, enable select/reselect) do not interrupt at all. | Doc (NCR 53C94/95/96 manual) + Behavioral (MAME `ncr53c90`, dingusppc `sc53c94`) | Interrupting on every command produced an endless-looking poll that read exactly like a hung driver | [[SCSI 53C96]] |
| VIA2 port A carries the per-slot interrupt lines **active low**, with internal video on bit 6; the DAFB's interrupt-clear registers fire on a **read** as well as a write. | Behavioral (MAME `iosb`, `dafb`) + ROM | Read back as all zeros the ROM's dispatcher sees "every slot at once" and can neither identify nor acknowledge a source; without read-clear the condition stays pending and the dispatcher storms | [[Video DAFB]], [[Quadra 650]] |
| The System's cursor task rides the DAFB **cursor-scanline** interrupt, not the VBL. | ROM + observed | The desktop enables the cursor swatch alone; with only a VBL modeled, mouse deltas accumulate correctly in the Cursor Device Manager's record and the pointer never moves | [[Video DAFB]] |
| The monitor sense lines identify the display, the drive latch is **active low**, and the 16-inch display needs a tied **pair**. Depth lives on the Antelope register, not DAFB configuration. | Doc (developer notes) + ROM | All six display sizes come up; the raster follows the monitor model, not the swatch timing counters | [[Video DAFB]] |
| SCC RR10 bits 7 and 6 are the **DPLL clock-missing latches** — read registers and write registers sharing a number are different registers. | Doc (Zilog Z8530) + ROM | A stub that echoed the guest's own `WR10 = $E0` back as RR10 reported "clock missing", so LocalTalk abandoned every transmit and node acquisition retried for ever, stalling startup. The driver lives in the System file, not an extension, which is why bisecting extensions never moved it | [[SCC Serial]] |
| The EASC's per-channel FIFO interrupt enables are extended registers **`$09`/`$29`**, and the interrupt output is a **level**, not an edge on the status bits. | Doc + ROM | Nothing in ROM or System ever writes `$0B`/`$2B`; and enabling an interrupt whose condition is already true must raise the line, which is exactly the Sound Manager's sequence | [[Apple Sound Chip]] |
| The startup chime is **CD-XA ADPCM** streamed from ROM into the FIFOs in 4-bit mode: 28-sample blocks, a parameter byte carrying filter (5:4) and shift (3:0), a two-tap predictor divided by 64. Linear FIFO bytes are signed PCM. | Doc (CD-XA) + ROM | Decoded it is a 1.34 s chord with a decaying envelope and no discontinuities; played as raw linear bytes it is 0.74 s of noise | [[Apple Sound Chip]] |
| An FPU operand's effective address must be stepped by the **operand's** size: the integer EA calculator only knows byte/word/long, and `FMOVE.X` moves twelve bytes. The predecrement `FMOVEM` register mask is the postincrement mask **reversed**. | Doc (M68000 PRM §1.2.3, §5) + ROM | The ROM's numeric glue saves a register in the slot an over-short push overwrites, so it returns a null pointer; and a regression test using FP0+FP7 could not see the reversal because mask `$81` is a palindrome | [[CPU 68040]] |
| In 24-bit mode the '040 folds high address bits away **in the MMU page tables**; in 32-bit mode the ROM instead maps `$80000000`–`$FFFFFFFF` transparently with `DTT1 = $807FC040`. | Doc (M68040 UM §3.2.2) + ROM | Read back live from the CPU at a fault; it is what turns a hidden flag bit in a pointer into a bus error | [[CPU 68040]], [[Quadra 650]] |
| This ROM tests a volume's "cleanly unmounted" flag during its boot mount (`BTST #8` on vcbAtrb at `$4080F814`) and **rebuilds** an unclean volume rather than refusing it — bounding each B-tree walk by `ceil(bytes ÷ recordSize)` through a **16-bit** `DIVU`. | ROM | A formatter that gave the extents tree 1 MB overflowed that divide, leaving the budget at 1, and the ROM refused every such volume. Apple's own media uses 11,264 bytes. The Classic ROM makes no such test, which is why only the Quadra ever showed it | [[SCSI Hard Disk]] |
| HFS catalog record data starts **word-aligned**, and Apple keeps the pad **outside** `ckrKeyLen`. | Doc (Inside Macintosh: Files) + Apple media | Folding the pad in dropped every even-length name — including "System" and "Finder" — from real Apple media, while volumes this project built listed clean because its builder folded the pad in too | [[SCSI Hard Disk]] |
| An injected trap must restore any guest memory it borrows. | ROM + observed | Leaving an A-line word in ApplScratch (`$0A78`, reserved for the running application) corrupted the Finder, which read its own scratch back and bus-errored about eleven frames later — surviving every change to the code that appeared to trigger it | [[Quadra 650]] |

## Verification instruments

Every "how it was confirmed" above was produced by the headless tooling, not by looking at the screen — structured dumps of the drive queue, unit table, and DCEs; instruction-level I/O traces; and marker-and-dump probes for hand-assembled code paths. See [[Debugging and Tooling]] for the tools, and [[Clean-Room Methodology]] for the discipline that requires each of these facts to be re-derived and written down rather than assumed.
