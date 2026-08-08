# Apple Sound Chip

The Quadra's audio hardware is an Enhanced Apple Sound Chip (EASC) at
`$50F14000` — a real sound device with two FIFOs, unlike the Classic's
[[Sound|per-scanline PWM buffer]] that the CPU has to feed by hand.

## Surface

| Address | Meaning |
|---|---|
| `+$000` | channel A FIFO — a byte write pushes one sample |
| `+$400` | channel B FIFO |
| `+$800` | chip identification |
| `+$804` | FIFO status — per-channel "has room" / "has drained" bits |
| `+$F08`, `+$F28` | per-channel FIFO control (bits 1–0 select the data format) |
| `+$F10`, `+$F30` | ADPCM predictor coefficients |
| extended `$09`, `$29` | per-channel FIFO interrupt enables |

Linear FIFO bytes are **signed** PCM and are offset-converted on the way out.

## Two faults that hung the whole OS

Clicking an alert sound used to freeze the machine with the cursor still moving
— the cursor rides the [[Video DAFB]] interrupt, so it survives anything the
main thread does. The Sound Manager spins on its channel's queue head until
playback drains it, and the chip never interrupted. Both causes were in the same
latch:

- **The per-channel FIFO interrupt enables are extended registers `$09` and
  `$29`, not `$0B`/`$2B`.** Nothing in the ROM or the System ever writes
  `$0B`/`$2B`, so a gate placed there keeps its reset value — disabled — for
  ever. The ROM writes 1 to `$09`/`$29` at init and drives the startup chime by
  **polling** `+$804` instead; the Sound Manager writes 0 to `$29` when it wants
  callbacks.
- **The interrupt output is a level, not an edge on the status bits.** Raising
  only when a bit becomes newly set means enabling an interrupt whose condition
  is *already* true does nothing — which is exactly the Sound Manager's
  sequence, since it switches on FIFO mode while the FIFO is empty and "there is
  room" is already true. The line is recomputed as (latched status AND enabled)
  whenever status, enable or mode changes.

## The startup chime is decoded, not sampled

The chime is not a bundled recording and not a synthesised approximation: the
ROM streams **CD-XA ADPCM** out of its own image into the FIFOs with the format
bits set to 4-bit mode, and the chip decodes it.

Each 28-sample block is preceded by a parameter byte — filter in bits 5:4, shift
in bits 3:0 — and reconstructed through a two-tap predictor divided by 64, whose
coefficients come from the documented power-up defaults in `+$F10`/`+$F30`.
Decoded properly it is a 1.34-second chord with a decaying envelope and no
discontinuities. Played as raw linear bytes it is 0.74 seconds of noise, which
is what it sounded like before the format was identified.

The same tone generator in ROM also produces the boot-failure chimes — a
four-voice sine synth that writes each sample to both FIFOs and polls `+$804`
between them. Seeing the CPU in that loop is therefore **not** by itself a sign
of failure; it plays on every healthy startup too. What distinguishes the two is
everything around it: a frozen tick count, interrupts masked at level 7, and low
memory still uninitialised.

## Related

[[Quadra 650]] · [[Sound]] · [[Debugging and Tooling]]
