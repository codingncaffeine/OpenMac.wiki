# Video DAFB

The Quadra 650's display controller, integrated into djMEMC on the 610/650/800
family: the "MEMC" DAFB variant, version 3, with an Antelope CLUT/DAC and 1 MB
of VRAM. No hardware cursor and no convolution — the NTSC/PAL modes are
documented non-functional on this variant.

## Register map

VRAM is a 2 MB window at `$F9000000` with 1 MB populated and mirrored. The
register file is 1 KB at `$F9800000`, in four 256-byte blocks: DAFB control, the
swatch timing generator, the RAMDAC, and the clock generator.

| Offset | Meaning | Offset | Meaning |
|---|---|---|---|
| `+$00` | framebuffer base, bits 20–9 | `+$100` | swatch mode |
| `+$04` | framebuffer base, bits 8–5 | `+$104` | interrupt enables (bit 0 = VBL) |
| `+$08` | stride, in 32-bit words | `+$108` | interrupt status (read) |
| `+$0C` | timing control | `+$114` | clear VBL interrupt |
| `+$10` | configuration | `+$148` | HPIX  `+$14C` VHLINE |
| `+$1C` | monitor sense (reads inverted) | `+$158` | VBP  `+$15C` VAL |
| `+$2C` | test/version (bits 15–9 = 3) | `+$200` | CLUT address |
| `+$300` | DP8534 clock generator | `+$210` | CLUT data (R, G, B bytes) |
| | | `+$220` | depth control |

## The monitor is the display

The resolution is not a setting inside the video chip — it is a property of the
**monitor plugged into the port**, which identifies itself through sense lines
the DAFB reads back at `+$1C`. Modelling that faithfully is what gives the
machine its six display sizes, chosen in the front end under Machine ▸ Monitor:

| | |
|---|---|
| 512×384 | 12-inch RGB |
| 640×480 | 13-inch RGB / VGA |
| 640×870 | 15-inch portrait |
| 832×624 | 16-inch |
| 1024×768 | 19-inch |
| 1152×870 | 21-inch two-page |

Three rules were needed to make all six work, and each was found by a display
that refused to come up:

- The **sense-drive latch is active low**.
- The 16-inch display is only recognised when a **tied pair** of sense lines is
  presented, not a single grounded line.
- **Depth stays on the Antelope register** (`+$220`), not in the DAFB's own
  configuration — changing colour depth and changing resolution are different
  chips answering.

⛔ A note for anyone extending this: the raster comes from the **monitor model**,
not from the swatch timing counters. Reading the resolution back out of the
swatch registers looks plausible and produces a display that is subtly wrong in
every mode but the one that was tested.

## Interrupts

The swatch generator raises interrupts per enabled condition — bit 0 is the
vertical blank, bit 2 is the cursor scanline. Two behaviors matter:

- The clear registers at `+$10C`/`+$114` fire on a **read** as well as a write.
  Without read-clear the condition stays pending, and the slot dispatcher storms
  forever.
- The System's **cursor task rides the cursor-scanline interrupt, not the VBL**.
  At the desktop the System enables the cursor swatch alone, so the model must
  gate each raised line on which swatch bits are actually enabled. Get this
  wrong and mouse deltas accumulate correctly in the Cursor Device Manager's
  record while the pointer never moves — the reports are formed, the bytes are
  clocked in, the ROM's service routine runs, and the task that consumes them
  simply never fires.

## Depth and the CLUT

The CLUT is written as an address followed by a three-phase R, G, B byte cycle
on the data register. A byte write to that register must pass **straight
through**: a read-modify-write there would advance the read phase and mangle the
palette. 1, 2, 4 and 8 bits per pixel are supported; at 24bpp each pixel is one
32-bit word in xRGB order.

The boot failure screen is drawn at 1bpp with a two-entry palette, which is why
a machine that dies before the System loads comes up stark black and white
rather than in the desktop's colours.

## Related

[[Quadra 650]] · [[Video]] (the Classic's framebuffer) · [[Clean-Room Receipts]]
