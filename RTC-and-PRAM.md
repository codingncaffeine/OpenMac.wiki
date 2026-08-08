# RTC and PRAM

The Macintosh real-time clock and parameter RAM live in one chip, addressed entirely through three [[VIA 6522]] port B lines — there is no memory-mapped register interface. This page documents the serial protocol and the register map behind it.

It is the same 343-0042 part on both machines: the [[Quadra 650]] bit-bangs the identical protocol through its VIA1, so one model serves both.

## Wire Protocol

| Line | VIA port B bit | Direction |
|---|---|---|
| Data | PB0 | bidirectional |
| Clock | PB1 | Mac → chip |
| `/Enable` | PB2 | Mac → chip (active low) |

Bytes are shifted MSB-first, sampled on the **rising** edge of the clock line, and only while `/Enable` is asserted (low):

```cpp
void Rtc::setLines(bool data, bool clock, bool enable) {
    const bool nowEnabled = !enable;
    if (!nowEnabled) {
        if (enabled_) { state_ = State::Command; bits_ = 0; extended_ = false; }  // deselect resets the protocol
        enabled_ = false;
        lastClock_ = clock;
        return;
    }
    enabled_ = true;
    if (!lastClock_ && clock) {   // rising edge
        ...
    }
}
```

Deselecting the chip (`/Enable` going high) resets the protocol state machine back to expecting a command byte — but, critically, **only the protocol state**. The 32-bit seconds counter and the 256-byte PRAM array are untouched. The same is true of the CPU's `RESET` instruction (see [[CPU 68000]]): it resets the RTC's `state_` machine but never the clock value or PRAM contents, matching real battery-backed hardware that keeps ticking and keeps its settings across a warm reset.

## Command Byte

The first byte of a transaction is 8 bits, MSB-first: bit 7 selects read (1) vs. write (0), bits 6-2 address one of 32 registers, and the pattern `%x0111xxx` (`cmd & 0x78 == 0x38`) is reserved as an **extended command** prefix rather than a register address — it's followed by a second command byte instead of data, giving access to the full 256-byte parameter RAM rather than just the 32-register window.

```
cmd:      [R/W][ addr:5 ][pad:2]
extended: cmd & 0x78 == 0x38  ->  a second byte gives the low bits of an 8-bit XPRAM address:
          xpramAddr = ((cmd & 0x07) << 5) | (extAddr >> 2)
```

## Register Map

| Register(s) | Contents |
|---|---|
| 0/4, 1/5, 2/6, 3/7 | The 32-bit seconds counter, one byte per register (each pair aliases the same byte) |
| 8-0x0B | A small window directly onto PRAM bytes 8-0x0B |
| 0x0C | Test register (accepted, ignored) |
| 0x0D | Write-protect: bit 7 set blocks all further writes except to this register itself |
| 0x10-0x1F | PRAM bytes 0-0x0F |
| extended (any) | The full 256-byte PRAM array, addressed as shown above |

Write-protect is honored in `writeRegister()` for every register except `0x0D` itself, so a protected clock can still be unprotected but not silently overwritten elsewhere.

## The One-Second Interrupt

`Machine::tickDevices` accumulates CPU cycles and, once 7,833,600 have elapsed (one second at the machine's 7.8336 MHz clock), calls `Rtc::tickSecond()` (incrementing the seconds counter) and pulses [[VIA 6522]] CA2 — the interrupt source the OS's one-second heartbeat rides on.

## Persistence — the part that survives being switched off

Parameter RAM is the only part of a Macintosh that survives power-off, and
everything the user sets that is not a file lives in it: the startup disk,
32-bit addressing, the alert volume, the date.

For a long time OpenMac's was `std::array<u8,256>` in the chip and nothing more,
so **every launch was a dead battery**. The ROM found blank PRAM, wrote its
defaults over the top, and the machine forgot every choice that had ever been
made in a control panel.

That is not a cosmetic loss. A machine with 136 MB fitted kept coming up in
**24-bit mode, where usable RAM is capped at 8 MB** — measurable as Gestalt
`'addr'` reading 4, meaning *32-bit capable, 32-bit addressing off* — so a
1988 application could be refused for lack of memory on a machine with 136 MB
in it. The Process Manager was telling the truth; the setting that fixes it
lives in PRAM, so it could never stick.

PRAM is now saved beside the front end's settings, per machine
(`pram-classic.bin`, `pram-quadra.bin`, plus a timestamp file). It is **loaded
before the machine runs a single frame** — the ROM reads PRAM during startup and
never asks again — and saved both when the app closes and whenever the machine
is torn down to change monitor or RAM.

⭐ **The blob is opaque on purpose**: a magic word, a version, the 256 XPRAM
bytes exactly as the guest wrote them, and the clock. Neither side interprets a
byte. So whatever a control panel stores comes back, including the parts of PRAM
nobody here has identified, and no byte offset ever has to be looked up. Time
spent switched off is added on load, the way a battery keeps counting.

The check that it is real rather than a formality: one boot leaves 29 of the 256
XPRAM bytes set; a second boot restored from the first comes back with 37 — the
machine accumulating state instead of starting over.

---
*Provenance for this page's reverse-engineered facts is recorded in the [[Clean-Room Receipts]] ledger.*
