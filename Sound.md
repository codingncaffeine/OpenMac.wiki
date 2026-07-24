# Sound

## The PWM Buffer

Sound is generated the same way the real logic board does it: a small buffer near the top of RAM holds one sample per scanline, and a fixed function of a few VIA bits turns each sample into an audible level. There's no separate sound chip to model.

```cpp
u32 Machine::soundBase() const {
    // Main sound/PWM buffer sits just below the top of RAM (alt buffer is
    // 0x5F00 lower), selected by PA3 (vSndPg2) -- INDEPENDENT of the video page.
    return static_cast<u32>(ram_.size()) - (soundAlt_ ? 0x5F00u : 0x0300u);
}
```

The sound buffer has its **own** page-select line — VIA port A bit 3 (`vSndPg2`) — separate from the video framebuffer's PA6 (`vPage2`, see [[Video]]), so the two pages move independently. That independence is load-bearing, not incidental: an earlier model tied the sound fetch to the *video* page (`screenAlt_`), and any title that double-buffers its display by flipping PA6 every frame — Dark Castle, for one — then dragged the sound read to the unwritten alternate buffer and turned the audio to garbage. See the [[VIA 6522]] port-A wiring, and the [[Clean-Room Receipts]] ledger for the provenance.

## Per-Scanline Sampling

Once per scanline, `Machine::runFrame` reads one byte from the sound buffer (the high byte of that line's word, in the buffer's big-endian layout), scales it by a 3-bit volume field on VIA port A, and gates the whole thing on a VIA port B bit:

```cpp
const u8 raw = ram_[(soundBase() + static_cast<u32>(line) * 2) & ramMask_];
const int vol = via_->ora() & 0x07;              // PA0-2: volume, 0-7
const bool enabled = (via_->orb() & 0x80) == 0;  // vSndEnb (PB7): high disables output
int s = 0x80;
// Reciprocal volume law (matches Mini vMac's SNDEMDEV): attenuate by 1/(8 - vol),
// so volume 0 is 1/8 scale (quiet but audible) and volume 7 is full scale -- not a
// linear (raw - 0x80) * vol / 7, which muted volume 0 outright.
if (enabled) s = 0x80 + (static_cast<int>(raw) - 0x80) / (8 - vol);
```

370 samples per frame at ~60.15 Hz works out to roughly **22.25 kHz**, unsigned 8-bit mono, centered on `0x80`. `drainAudio()` hands the accumulated buffer to the caller and clears it (capped at 8192 buffered samples so an undrained buffer can't grow unbounded).

The buffer gate reads the CPU-written `vSndEnb` latch (ORB bit 7), *not* the live pin — so the separate, rarely-used T1-timer square-wave path (which toggles PB7 directly to sound a fixed tone) doesn't chop or silence the Sound Manager's buffer output when a title runs the timer.

## Why This Matters

Because OpenMac samples the ROM's own PWM output buffer directly, rather than hooking a separate synthesizer or decoding a bundled recording, the startup chime and every system beep are the ROM's own generated waveform — bit-for-bit what this specific ROM produces, with no audio-decoding dependency in the core and no Apple-trademarked audio asset to ship.

---
*Provenance for this page's reverse-engineered facts is recorded in the [[Clean-Room Receipts]] ledger.*
