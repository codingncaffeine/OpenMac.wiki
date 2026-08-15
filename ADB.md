# ADB (Apple Desktop Bus)

ADB is a single shared serial bus carrying both the keyboard and the mouse, arbitrated entirely by the host — there is no independent ADB controller chip; the transceiver logic lives in the [[VIA 6522]]'s port B and shift register. This page documents the protocol as OpenMac models it, and — because getting live input safely into a booting machine turned out to be the single hardest reverse-engineering problem in the whole ADB stack — the specific boot-time wedge bugs and their fixes in detail.

## Transaction State

Two VIA port B bits (4-5) carry a 2-bit transceiver state: `0` = command, `1`/`2` = the two data bytes of a response, `3` = idle. Port B bit 3 is the transceiver's interrupt line, held toward the CPU through `Machine::wireVia`'s `inB` callback.

Every ADB command byte has the same shape:

```
[ addr:4 ][ cmd:2 ][ reg:2 ]
cmd: 0 = SendReset, 1 = Flush, 2 = Listen, 3 = Talk
```

Two devices hang off the bus: a keyboard at address 2 and a mouse at address 3 (both re-homeable via Listen register 3, below).

## Talk Responses

**Keyboard**

| Register | Contents |
|---|---|
| 0 | Up to two queued key-transition bytes (`code \| 0x80` for key-up), or nothing if the queue is empty |
| 2 | Modifier/LED register — one bit per modifier, **0 means the key is down** (Command/Option/Shift/Control/CapsLock) |
| 3 | `0x62 0x02` — exceptional-event + SRQ + address 2 + handler ID 2 (extended keyboard) |

The key codes on the bus are the keyboard's **raw** codes, not the virtual key
codes applications see; the System's `KMAP` resource for the handler ID does
that translation. The two differ where it matters: Control is raw `$36`
(virtual `$3B`) and the arrows are raw `$3B`–`$3E` (virtual `$7B`–`$7E`).
On the Extended keyboard raw `$7B`/`$7D`/`$7E` are the *right-hand*
Shift/Option/Control, so a front end that put the virtual arrow codes on the
bus was pressing modifiers — arrows behaved as Shift, Ctrl behaved as Left
arrow — on all three machines, since they share the keyboard model. Verified
headless: raw `$3E`/`$3C` move the Finder's icon selection, `$7E`/`$7C` do
nothing visible.

**Mouse**

| Register | Contents |
|---|---|
| 0 | Relative motion: byte 0 = button (0 = down) + 7-bit signed Y delta; byte 1 = `0x80` + 7-bit signed X delta. Deltas are clamped to ±63 per poll. |
| 3 | `0x63 0x01` — exceptional-event + SRQ + address 3 + handler ID 1 (100 cpi mouse) |

A Talk to register 0 with nothing to report returns no data at all — silence, not a pair of zero bytes — which is how the ROM tells "empty" from "just no motion this poll" apart from a real report.

## Listen Register 3: Address Relocation

The ROM resolves address collisions during bus enumeration by re-homing a device with `Listen 3`, sending two data bytes; the low nibble of the first byte becomes the device's new bus address. OpenMac's transceiver actually moves the addressed device (keyboard or mouse) to match, rather than just accepting and ignoring the write, since the ROM depends on the device really answering at its new address afterward.

## Service Requests (SRQ) — Needed for BOTH Devices

A device with pending data that *isn't* the one just polled asserts SRQ by pulling the bus during another device's response window, prompting the ADB manager to poll around and find it:

```cpp
const int polled = (cmd_ >> 4) & 0xF;
const bool kbdWants   = polled != kbdAddr_   && kbdHead_ != kbdTail_;
const bool mouseWants = polled != mouseAddr_ && mousePending_;
int_ = !(kbdWants || mouseWants);
```

This has to work in **both directions**: the ROM-disk boot (System 6.0.3 from ROM) autopolls only the keyboard, so without a mouse SRQ the cursor would never move; the floppy boot (System 6.0.8) autopolls only the mouse, so without a keyboard SRQ typed keys would never register. Both paths are exercised and both need this mechanism.

## The Boot-Time Wedge: Two Root Causes

Getting mouse or keyboard input to arrive safely *while the machine is still booting* — not just once it settles at an idle desktop — surfaced two separate, subtle bugs, both around state transitions rather than the wire protocol itself. Neither one ever showed up on a clean boot, because a clean boot's mouse/keyboard genuinely have no data to send until the desktop is already up.

**1. `/INT` must stay high through an entire response, never pulse.**

```cpp
u8 AdbTransceiver::cpuShiftIn() {
    if ((state_ == 1 || state_ == 2) && idx_ < len_) {
        // /INT is held HIGH for the ENTIRE response, not pulsed between the
        // two bytes. A mid-transfer LOW makes the ROM's ADB ISR read the
        // poll as unsolicited device data and wedge the boot.
        return buf_[idx_++];
    }
    ...
}
```

An earlier version pulsed the interrupt line low between the two response bytes of a Talk. The ROM's ADB interrupt handler reads a mid-response `/INT` edge as *unsolicited* device data arriving out of turn, rather than the second half of a normal poll response — and wedges. The fix holds `/INT` high for the whole two-byte response; a real report is distinguished from an empty poll by the byte value clocked in (`0xFF` = empty), never by an interrupt edge.

**2. The shift-clock gate must not require a "transaction open."**

`Machine::adbMaybeClock()` originally only clocked a pending shift while a command transaction was formally open (`transactionOpen()`). After the once-per-frame idle wake (below) re-stages a device's data, the ROM reads it by moving to state 1/2 **without re-issuing a command** — so `open_` is still false, and gating the shift on it left the ADB state machine spinning forever, waiting for a shift-register interrupt that was never going to come because nothing had armed it. The fix clocks any non-idle state whenever the VIA has actually armed the shift register, regardless of whether a command transaction is "open":

```cpp
// Any non-idle state clocks when the ROM has armed the SR... Mini vMac's
// ADB_DoNewState services states 0/1/2 unconditionally; match that.
const bool canClock = st != 3;
```

Both fixes were verified headless: a synthetic mouse burst injected mid-boot now reaches the desktop pixel-identically to a clean boot, with the keyboard polled and every mouse report consumed — see [[Debugging and Tooling]].

## The Once-Per-Frame Idle Wake

The ROM stops actively polling ADB once nothing has answered for a while; merely asserting the interrupt line has no effect on its own if there's no data behind it — the ADB manager treats a bare interrupt with nothing to show for it as a bus reset and answers accordingly. So once per frame, if the bus is idle and a device has data pending, `Machine::runFrame` re-stages that device's last Talk response (`reStageLastTalk()`) and fires a shift completion, nudging the round-robin poll back to life:

```cpp
if (adbPending_ == 0 && adb_->state() == 3 && adb_->hasPendingEvent()) {
    adb_->reStageLastTalk();
    via_->completeShift(true, 0xFF);
}
```

This nudge has to be used carefully: during the boot-time "wait for the ADB bus to go idle" spin, the ROM is deliberately *not* polling, so a wake there just keeps re-arming a bus the ROM wants to leave alone — an early version of this deadlocked the boot outright when a mouse moved during that specific window. `Machine` tracks whether recent wakes are actually producing polls (`adbWakeStreak_`); if eight consecutive wakes produce nothing, it backs off and flushes the stale input (`flushStaleInput()`) instead of nudging again, letting the bus reach true idle. Real desktop input is never dropped this way — there, the ROM is actually polling, so every wake bumps the poll counters and resets the streak.

## Related

- [[Boot Process]] — the Cmd-Opt-X-O keycodes this same transceiver injects to force the ROM disk
- [[VIA 6522]] — the shift register and port B lines ADB rides on
- [[Debugging and Tooling]] — `--trace-adb` and the ADB command/response trace

---
*Provenance for this page's reverse-engineered facts is recorded in the [[Clean-Room Receipts]] ledger.*
