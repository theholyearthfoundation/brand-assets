# logos/: the foundation's pictures, and where each came from

These are pictures, not master files. A master file from the foundation replaces any of them. All rights stay with
The Holy Earth Foundation.

## The two pictures Christopher added

Christopher, who looks after these pages, added both by hand. They are here exactly as he added them. Nothing in
them was changed, and their names are his.

| File | What it shows | Where it came from |
|---|---|---|
| `THEF_mandela.jpeg` | The foundation's mandala: a golden sphere that holds a heart, a crescent and a star, with rays all round, on black. 1223 by 1286 pixels | Christopher originally downloaded it from the foundation's own website, which is built on Wix (his word, 2026-12-12). He added it by hand and brought it onto this branch on 2026-12-11. Isaiah (Kenney), the foundation's founder, holds the original files. A master file from him replaces this picture |
| `THEF_mandela-redraw.svg` | A vector redraw of `THEF_mandela.jpeg`, drawn by hand on 2026-12-14 by a helper (Alfred · ClaudeCodeCLI · Anthropic [Opus-5.5]), for the foundation to accept or refuse; **the original stays the mark**. Simplified: the glass, the glow and the fine rays become plain gradients and 61 lines at the measured angles; the heart, crescent, star and cross sit on the picture's own lines | Measured from `THEF_mandela.jpeg`; no outside source |
| `P&M_mandela.avif` | The Plants and Miracles mandala: a sphere that holds a heart with leaves, with rays, on black. 398 by 430 pixels | Saved by Christopher from iamoneself.com, the I Am One Self retreats site. Brought onto this branch on 2026-12-11 |

So that anyone can tell the files are unchanged, here are their fingerprints (SHA-256):

- `THEF_mandela.jpeg`: `99e0d9821aa46a1df1f697f2fefebfae6db956d2548def458bffbbbc42a1b3eb`
- `P&M_mandela.avif`: `030ae15a5e644965eaca56abf216c2f964e5730f1ecb5223d72a70205f7bc6d8`

## clear/: the same marks with a clear ground

For places where a black square behind the mark would show: the foot of a printed page, a slide, a light page.

| File | What it is | How it was made |
|---|---|---|
| `clear/thef-mandala-clear-1024.png`, `-256.png`, `-64.png` | The mandala from `THEF_mandela.jpeg` with its black ground taken away and its rays kept. Cut close, so it reads in small places | Made on 2026-12-11 by a helper (Alfred · ClaudeCodeCLI · Anthropic [Fable-5.2]). See below |
| `clear/thef-mandala-clear-wide-1024.png` | The same, cut wide: the whole picture with all its rays | The same way |
| `clear/golden-heart-clear-256.png`, `-128.png`, `-64.png` | The golden heart, cut close | A copy of the files in [`../raster/`](../raster/), made on 2026-12-08 from the site's own icon. They are soft, because that icon is small |

### How the black was taken away

Nothing was redrawn or recoloured.

- **Outside the sphere, brightness becomes transparency.** A bright ray stays. A dim one turns faint. Black turns
  fully clear. So the glow fades out, and there is no dark edge round it.
- **The sphere itself stays whole.** Its own dark amber is part of the mandala, so it stays dark on a white page.
- On a black page the picture looks as it did. This was checked inside the sphere, pixel by pixel.
- In the three close files the rays thin out from the sphere's rim and end softly in a circle. In the wide file they
  run as far as the picture does.
- The 1024 pixel close file is enlarged (the sphere is about 390 pixels across in the picture), so it is a little
  soft. The 256, the 64 and the wide file are sharp.

It was looked at on a white page and on a dark page before it was kept.

## Where the mandala is used

`clear/thef-mandala-clear-64.png` is the mark at the foot of the foundation's printed pages. Its copy is
`assets/theholyearthfoundation-favicon.png` in `ops-standard-operating-procedures` and in `proposals`. It takes the
place of a small, blurry copy of the golden heart.
