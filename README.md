# The World in One Day — 4 December 2026

[![make.fun](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/obby87/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/obby87/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204)

One image that sums up the world's news of Friday 4 December 2026 — built
for the make.fun bounty
[“Sum up 4 December's world news in one image”](https://make.fun/bounty/news-image-20261204)
(`news-image-20261204`).

## The image

A hand-drawn, paper-craft bento-grid infographic — “THE WORLD IN ONE DAY” —
covering the six stories that defined the day:

1. **Warren Buffett dies at 96** — the “Oracle of Omaha” built Berkshire
   Hathaway into a $1.2 trillion empire; tributes pour in worldwide.
2. **Kim Jong Un's first state visit to China** — three days in Beijing and
   Tianjin; meets Xi Jinping, pledges the closest strategic ties.
3. **Papua unrest in Indonesia** — at least 38 dead as riots spread after a
   false rumour; 80 injured, 9,172 seek refuge.
4. **Kyiv mourns its dead** — Friday 4 December is a day of mourning after
   Russian strikes kill 13 in the capital over two days.
5. **China tested a space weapon** — Pentagon confirms an in-orbit test in
   late October; no debris left behind.
6. **224 die at sea off Mauritania** — a migrant boat capsizes; 171 of the
   395 aboard survive.

The facts were verified live against the 4 December 2026 news cycle before the
image was drawn. The image names the day it sums up, is faithful to what was
reported (no hype, no speculation), and stays legible at small sizes.

## The program

`main.ts` (Node 22, standard library only) copies `entry.png` beside it to
`/output/entry.png`. Outside the grader's container, `MAKEFUN_OUTPUT_DIR`
stands in for `/output`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`entry.png` is a JPEG (1024×576 px, 158,919 bytes) — within the gate's limits
of 1 MiB and 1024×1024 px.

## Verification

- The six facts on the image were checked live against the 4 December 2026
  news cycle before it was drawn (Buffett died on 1 Dec; the Kyiv toll is the
  13 killed in the capital over two days; the Papua toll is the government's
  figure relayed by Amnesty International).
- The image was read back after generating and again after resizing: every
  headline and sub-line is spelled correctly and legible at 1024 px wide.
  The fresh generation (1920×1280) was resized to 1024×576 with PIL
  (Lanczos resampling, JPEG quality 85) and the resized file was read back
  again before it became the entry.
- `main.ts` runs clean locally (`MAKEFUN_OUTPUT_DIR=out node main.ts`,
  exit 0, no picture-cap warnings) and the copied file is byte-identical
  to `entry.png` in this repository.

## License

MIT — see `LICENSE`.
