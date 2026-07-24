# Video

## Framebuffer

A 512×342, 1-bit-per-pixel monochrome framebuffer lives directly in main RAM — there is no separate video chip or dedicated framebuffer memory. Its base address is computed relative to the top of RAM and depends on which of two buffers is currently selected:

```cpp
u32 Machine::screenBase() const {
    return static_cast<u32>(ram_.size()) - (screenAlt_ ? 0xD900u : 0x5900u);
}
```

`screenAlt_` is toggled by [[VIA 6522]] port A bit 6 (`vPage2`; `0` selects the alternate buffer), set in `wireVia`'s `outA` callback. [[Sound]] has its **own** independent page-select line (PA3, `vSndPg2`) and does *not* ride this one — an important distinction, since a program that page-flips the display must not disturb where sound is read from (see [[Sound]] and the [[Clean-Room Receipts]] ledger).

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

A set bit is black and a clear bit white — the Macintosh convention, so a freshly-cleared screen is white.

## Timing

A frame is `kLinesPerFrame = 370` scanlines of `kCyclesPerLine = 352` CPU cycles each — 130,240 cycles per frame. At the machine's 7.8336 MHz clock that's 7,833,600 / 130,240 ≈ **60.15 Hz**, matching the real Macintosh Classic's vertical refresh rate.

`/VBL` is delivered on [[VIA 6522]] CA1, active-low: set high at the start of line 0 (the beam drawing) and pulsed low at line `kScreenH` (342) — so blanking is modeled as the last 28 lines of each 370-line frame, exactly where the visible 342-line picture ends. That interrupt is what the OS's `VBLTask` chain and cursor tracking ride on; see the [[Architecture]] page's frame-loop section for where it falls in the per-frame sequence.

## What Is and Isn't Modeled

Two honest caveats, in keeping with the rest of this wiki:

- **Whole-frame snapshot, not a live raster.** The picture is produced by converting the entire framebuffer to pixels in one pass (`renderScreen`) whenever the host asks for a frame — it is not scanned out line-by-line as a CRT does. The *vertical* timing software actually depends on, the `/VBL` interrupt at line 342, is modeled; but a program that rewrites the framebuffer partway down a frame won't produce a torn or beam-raced image, because the snapshot reflects RAM as it stands when the host renders. On the Classic, where essentially nothing races the beam, this is indistinguishable in practice.
- **No hardware cursor.** The arrow is composited into this same framebuffer by the Toolbox in software — there is no hardware sprite or cursor plane on this machine, so there is nothing separate to emulate. The cursor you see is real ROM/OS code writing pixels, moved by the [[ADB]] mouse deltas.

---
*Provenance for this page's reverse-engineered facts is recorded in the [[Clean-Room Receipts]] ledger.*
