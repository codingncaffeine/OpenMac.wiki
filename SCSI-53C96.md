# SCSI 53C96

The Quadra's SCSI controller — an NCR 53C96, a very different animal from the
Classic's [[SCSI Hard Disk|NCR 5380]]. Where the 5380 is a bag of latches the
driver drives by hand, the 53C96 is a sequencer: the driver loads a command, the
chip runs a whole bus phase, and an interrupt reports what happened.

Registers live at `$50F10000`; the pseudo-DMA port is a separate lane at
`$50F10100`. Both are reached through the [[Quadra 650]] I/O window.

## Pseudo-DMA, and the fault that is a handshake

The single most important behavior on this chip is not a register at all:

> On real hardware, a pseudo-DMA access made while the chip is **not** asserting
> DRQ is a genuine 68k **bus error**. The fault *is* the not-ready handshake.

Drivers are structured around catching it — they burst `MOVE.W`/`MOVE.L` at the
port and let the exception handler unwind a transfer that ran dry. An
implementation whose port always succeeds looks correct in isolation and then
inverts the driver's bookkeeping, because the driver never learns the chip
wasn't ready. The port here bus-errors when DRQ is low, and DRQ is wired to
VIA2's IFR bit 0 the way the hardware wires it.

The word lane is a true 16-bit port: a word read moves two data bytes.

## Command protocol

Select, feed, DMA-chunk and per-byte transfer were rebuilt against the NCR
53C94/95/96 data manual. Two facts about the chip's *status* surface are
load-bearing and are easy to model wrongly:

- The **FIFO-flags register's top three bits mirror the sequence step**, and the
  SCSI Manager judges whether a selection succeeded by reading that register —
  not the interrupt-status register you would expect.
- Interrupt behavior is **per command**, and some commands do not interrupt at
  all. `CMD_ENA_SEL_RESEL` ($44) is one of them; a model that interrupts on
  every command produces an endless-looking poll that reads exactly like a hung
  driver.

## Multiple targets

The bus carries more than one device. The machine presents:

| ID | Device |
|---|---|
| 0 | the hard disk |
| 1 | the second disk seat — used for the host-folder "drop box" volume |
| 4 | an Ethernet adapter (permissive vendor CDBs; unknown ones are logged) |
| 6 | the CD-ROM drive |

Each disk seat carries its own copy of the [[SCSI Hard Disk|hand-built 68k
driver]], parameterised by target ID, drive number and unit-table slot, so the
two instances never collide.

## Why the machine serves Prime

The ROM's **old-API SCSI Manager routes our driver's data phase into its own
discard drain** — measured: every byte of a correct Master Directory Block is
read out of the chip and thrown away, 512 bytes per transaction, with the CDB
and the LBA both correct. The volume can never mount that way.

The machine therefore serves the on-disk driver's Prime entry directly in C++,
moving bytes between the backing image and the guest's buffer and returning
through the guest's own `jIODone`. The guest keeps its driver, its Device
Control Entry and its completion path; only the transfer is short-circuited.
Writes ride the same path, which is what makes installing a System onto the disk
possible.

Full detail — the partition map, the driver's source, and the unit-table
install — is on [[SCSI Hard Disk]].

## Related

[[Quadra 650]] · [[SCSI Hard Disk]] · [[Debugging and Tooling]]
