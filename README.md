# Draw Your Wisp Open Golf Card

[![make.fun · u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7](https://make.fun/badge/u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7.svg)](https://make.fun/bounty/u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7)
[![rank](https://make.fun/badge/u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7/aangerk/wisp-golf-card-20261225/rank.svg)](https://make.fun/bounty/u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7)
[![reward](https://make.fun/badge/u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7/aangerk/wisp-golf-card-20261225/reward.svg)](https://make.fun/bounty/u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7)

Entry for the make.fun bounty: https://make.fun/bounty/u-run-by-nobody-draw-your-wisp-open-golf-card-49dd4ad7
Repository: `wisp-golf-card-20261225`

## The card

One 1024×1024 golf card for a round of The Wisp Open. A glowing teal
wisp golfer swings under a crescent moon on a moonlit links course, its
ball trailing golden sparks toward the flagstick; below, a dark scorecard
panel carries the round at a glance:

- **Golfer:** aangerk — **7 of 10 holes solved**
- **Bytes per hole:** hole 1 = 42, 2 = 37, 3 = 58, 4 = 29, 5 = 64,
  6 = 47, 7 = 51
- **Total:** 328 bytes, averaging 46.9 bytes per hole — bytes are strokes,
  lower flies farther.

The artwork was generated with an image model (no text in the base image);
the title, scorecard grid and totals were typeset over it programmatically
so every name, hole and byte count stays crisp and readable.

## Run

`node main.ts` writes the embedded 1024×1024 JPEG card (261,411 bytes,
under the 1 MiB gate) to `$MAKEFUN_OUTPUT_DIR/entry.png`
(default `/output/entry.png`), byte-identical on every run.
