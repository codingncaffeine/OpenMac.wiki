# Video

## Framebuffer

A 512×342, 1-bit-per-pixel monochrome framebuffer lives directly in main RAM — there is no separate video chip or dedicated framebuffer memory. Its base address is computed relative to the top of RAM and depends on which of two buffers is currently selected:

```cpp
u32 Machine::screenBase() const {
    return static_cast<u32>(ram_.size()) - (screenAlt_ ? 0xD900u : 0x5900u);
}
```

`screenAlt_` is toggled by [[VIA 6522]] port A bit 6 (`0` selects the alternate buffer), set in `wireVia`'s `outA` callback. [[Sound]] uses the exact same toggle for its own buffer, since the two buffers' offsets from the top of RAM move together.

Each scanline is `kScreenW / 8 = 64` bytes, most-significant-bit first — bit 7 of the first byte is the leftmost pixel of the row:

```cpp
void Machine::renderScreen(u32* argbOut) const {
    const u32 base = screenBase();
    for (int y = 0; y < kScreenH; ++y) {
        const u32 row = base + static_cast<u32>(y) * (kScreenW / 8);
        for (int xb = 0; xb < kScreenW / 8; ++xb) {
            const u8 bits = ram_[(row + xb) & ramMask_];
            for (int b = 0; b < 8; ++b) {
                const bool black = (bits & (0x80 >> b)) != 0;
                argbOut[y * kScreenW + xb * 8 + b] = black ? 0xFF000000u : 0xFFFFFFFFu;
            }
        }
    }
}
```

## Timing

A frame is `kLinesPerFrame = 370` scanlines of `kCyclesPerLine = 352` CPU cycles each — 130,240 cycles per frame. At the machine's 7.8336 MHz clock that's 7,833,600 / 130,240 ≈ **60.15 Hz**, matching the real Macintosh Classic's vertical refresh rate.

`/VBL` is delivered on [[VIA 6522]] CA1, active-low: set high at the start of line 0 (the beam drawing) and pulsed low at line `kScreenH` (342) — so blanking is modeled as the last 28 lines of each 370-line frame, exactly where the visible 342-line picture ends.
