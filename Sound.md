# Sound

## The PWM Buffer

Sound is generated the same way the real logic board does it: a small buffer near the top of RAM holds one sample per scanline, and a fixed function of a few VIA bits turns each sample into an audible level. There's no separate sound chip to model.

```cpp
u32 Machine::soundBase() const {
    // Main sound/PWM buffer sits just below the top of RAM (alt buffer is
    // 0x5F00 lower). 370 words, one scanned per horizontal line.
    return static_cast<u32>(ram_.size()) - (screenAlt_ ? 0x5F00u : 0x0300u);
}
```

It shares the same main/alternate buffer toggle as [[Video]] (VIA port A bit 6).

## Per-Scanline Sampling

Once per scanline, `Machine::runFrame` reads one byte from the sound buffer (the high byte of that line's word, in the buffer's big-endian layout), scales it by a 3-bit volume field on VIA port A, and gates the whole thing on a VIA port B bit:

```cpp
const u8 raw = ram_[(soundBase() + static_cast<u32>(line) * 2) & ramMask_];
const int vol = via_->ora() & 0x07;              // PA0-2: volume, 0-7
const bool enabled = (via_->orb() & 0x80) == 0;  // PB7 high disables output
int s = 0x80;
if (enabled && vol != 0) s = 0x80 + ((static_cast<int>(raw) - 0x80) * vol) / 7;
```

370 samples per frame at ~60.15 Hz works out to roughly **22.25 kHz**, unsigned 8-bit mono, centered on `0x80`. `drainAudio()` hands the accumulated buffer to the caller and clears it (capped at 8192 buffered samples so an undrained buffer can't grow unbounded).

## Why This Matters

Because OpenMac samples the ROM's own PWM output buffer directly, rather than hooking a separate synthesizer or decoding a bundled recording, the startup chime and every system beep are the ROM's own generated waveform — bit-for-bit what this specific ROM produces, with no audio-decoding dependency in the core and no Apple-trademarked audio asset to ship.
