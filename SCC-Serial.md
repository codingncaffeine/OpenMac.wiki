# SCC (Serial)

Both machines carry a Zilog Z8530 SCC, and they are modeled to very different
depths. The Classic has a minimal stub — enough for the ROM's boot-time presence
checks. The [[Quadra 650]] has a real chip model, because it turned out that
nothing less would let System 7.5 finish starting up.

Neither moves bytes over a modeled serial *line* yet; real serial I/O is future
work.

## The Classic's stub

Each port's control and data registers split on address bit 2 (`addr & 4`):
control at the base and base+2, data at base+4 and base+6. Control access uses
the SCC's register-pointer convention — the first write selects a register, the
*next* control write is the data.

Writes whose top nibble is non-zero are SCC command bytes, which combine a
register select with a command in the same byte. They are folded into a fresh
register-select rather than treated as the second half of a pending
pointer-then-data pair; otherwise a command arriving mid-sequence leaves the
state machine waiting for a data byte that never comes.

Only two read registers are modeled, with fixed values: RR0 = `$04` (transmit
buffer empty) and RR1 = `$01` (all sent). Everything else reads zero.

⚠ Under System 7 that is not quite enough even on the Classic: **RR0 must also
carry transmit-underrun (bit 6) and sync/hunt (bit 4)**, or LocalTalk node
acquisition spins at the Welcome screen for ever.

## The Quadra's chip — and the bug that hid behind an echo

The installed 7.5 disk used to stall about 5% into the extension parade, cursor
still moving. The cause was the SCC stub, and the stalled thread was
**AppleTalk's LocalTalk driver — which lives in the System file, not in an
extension**, so bisecting extensions could never have moved it.

⛔ **The stub answered RR10 out of the register file the guest itself had
written.** The driver programs channel B for SDLC/FM0 with `WR10 = $E0` (FM0
plus CRC preset), later issues `WR14 = $41` (DPLL *reset missing clock* plus BRG
enable), then selects RR10 and tests its top bit. **RR10 bits 7 and 6 are the
DPLL clock-missing latches** — and a stub whose default is "return whatever was
written to this number" handed back `$E0`, bit 7 set, meaning *clock missing*.
Every transmit was abandoned before a byte left the chip. Node acquisition
retried once a second for ever, and the System's startup thread waited on a busy
flag that nothing would ever clear.

The general lesson is worth stating plainly: **an echo stub fabricates status.**
Write registers and read registers that share a number are different registers,
and returning the guest's own value invents a hardware condition that no real
chip was reporting.

### What is modeled now

- **Four ports**: control B at +0, control A at +2, data B at +4, data A at +6.
  The old stub split control from data on bit **1** and took the pointer from the
  low **nibble**, so command `$28` selected WR8 — two decode errors that
  cancelled each other out often enough to look like it worked.
- The register pointer and WR0's command field.
- A transmitter with byte pacing (~1150 cycles per byte) and the transmit
  underrun / end-of-message latch.
- RR3 interrupt-pending bits and RR2's modified vector.
- DPLL commands, which **clear** the clock-missing latches.

Nothing arrives on an unconnected port, so once reset those latches stay clear —
which is precisely how a real Macintosh with nothing plugged into the printer
port still finishes AppleTalk startup. The driver now sends its three-byte
enquiry frames with end-of-message set, and the machine reaches the Finder.

The SCC drives **IPL 4** on the Quadra, above VIA2 and VIA1, per the IOSB
priority order.

---
*Provenance for this page's reverse-engineered facts is recorded in the [[Clean-Room Receipts]] ledger.*
