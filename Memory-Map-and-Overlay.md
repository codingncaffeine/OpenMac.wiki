# Memory Map and Overlay

## Address Map

`Machine::read8`/`write8` decode the full 24-bit address space with a simple ordered set of range checks, matching the Macintosh Classic's real bus layout:

| Range | Contents |
|---|---|
| `$000000`-`$3FFFFF` | RAM (or a read-only ROM mirror while the boot overlay is active — see below) |
| `$400000`-`$57FFFF` | ROM, mirrored to fill the window |
| `$580000`-`$5FFFFF` | [[SCSI Hard Disk]] (NCR 5380 controller; register = `(addr >> 4) & 7`) |
| `$600000`-`$7FFFFF` | RAM alias while the overlay is active; an unmapped hole otherwise |
| `$800000`-`$BFFFFF` | [[SCC Serial]] (Zilog Z8530) |
| `$C00000`-`$DFFFFF` | [[Disk IWM and Sony]] (floppy controller) |
| `$E00000`-`$EFFFFF` | [[VIA 6522]] |
| `$F00000`-`$FFFFFF` | unmapped |

Reads and writes to unmapped or not-yet-modeled regions are logged to the machine's rolling access log (capped at 400 entries) rather than silently ignored, tagged by what was being attempted (`HOLE`, `ROMW`, `HI`, `SCCd`, and so on) — the same instrument-first discipline used throughout the project (see [[Debugging and Tooling]]).

## RAM and ROM Sizing

RAM size is configurable (1, 2, 2.5, or 4 MB via `Config::ramSize`) — the memory configurations a real Macintosh Classic supported, from the 1 MB soldered on the logic board up to 4 MB with a RAM expansion card fitted. Both RAM and ROM are masked to a power-of-two size for fast wraparound addressing (`ramMask_`, `romMask_`) — the ROM image (512 KB on the Classic) is padded with `0xFF` up to the next power of two if it isn't one already, then mirrored across its window by masking.

## The Boot Overlay

At reset, the 68000 needs its reset vectors (SSP and PC, see [[CPU 68000]]) from address 0 — but address 0 is ordinarily RAM, which powers up with undefined contents. Real hardware solves this with a boot overlay: while active, it mirrors the ROM read-only at the bottom of the address space, so the reset vectors and early boot code come from ROM instead of garbage, while writes still land in the real RAM underneath the mirror.

The detail that actually matters for correct emulation is that this latch is **one-way**:

```cpp
via_->outA = [this](u8 value, u8 ddr) {
    // The boot overlay is a one-way latch: power-on sets it, the ROM's
    // first driven PA4=0 clears it, and after that PA4 can never set it
    // again (only a power-on reset does). The ROM later drives PA4 high
    // for its own purposes; the hardware ignores that for the overlay.
    if ((ddr & 0x10) && !(value & 0x10)) overlay_ = false;
    ...
};
```

Power-on sets it; the first time the ROM drives VIA port A bit 4 low, it clears — and nothing sets it back, including the ROM driving that same pin high again later for an unrelated purpose, and including the 68000 `RESET` instruction, which resets peripherals (see [[CPU 68000]]) but was never wired to relatch the overlay. An early model that treated the overlay as "mirrors whatever the pin currently reads" corrupted low memory the moment the ROM reused the pin, producing bad jumps that took real effort to trace back to the overlay logic; modeling it as a proper one-way latch fixed it.

While active, the overlay affects reads only, and only within the ROM-image-sized window at the bottom of memory plus its RAM-alias mirror at `$600000`-`$7FFFFF`; every write always reaches real RAM regardless of overlay state.

## KeyMap Instrumentation

As a standing piece of reverse-engineering instrumentation (not something a real Mac has), `read8` tracks every read of the low-memory KeyMap region (`$174`-`$183`) — the first PC that ever reads it, and every distinct PC that does — which is exactly what made it possible to enumerate every ROM routine that consults the keyboard state during the [[Boot Process]] investigation.

---
*Provenance for this page's reverse-engineered facts is recorded in the [[Clean-Room Receipts]] ledger.*
