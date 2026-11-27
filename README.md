[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/gunawanp-ux/png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/gunawanp-ux/png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

# png-squeeze

Losslessly re-writes 1280×720 RGBA screenshots as the smallest PNG possible, for the [make.fun png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127) bounty.

`main.ts` (Node 22, built-ins only) answers all 8 instances of a set in one run: it reads `/input/<id>/image.png` and writes `/output/<id>/image.png`.

## How it works

1. **Decode** the stored PNG to RGBA.
2. **Reduce the colour type**: a palette when the image has at most 256 colours (two palette orderings — by count and by luminance, transparent entries first), grey / grey+alpha when every pixel is grey, RGB when opaque, RGBA otherwise; a single fully-transparent value is keyed with `tRNS` instead of an alpha channel.
3. **Screen per-row filter schemes** for every form — each fixed filter, the minimum-signed-sum heuristic, the fewest-distinct-pairs heuristic, and a brute-force row choice (each row's five trials compressed with zlib at level 6 against the previous 32 KiB) — weighing each with zlib level 6.
4. **Re-compress the three best candidates** with zlib level 9 (plus extra strategies on the winner) and keep the smallest file.

All work is fixed per image — no clock, no randomness — so two runs write identical bytes. Runtime on the practice set is ~16 s locally for all 8 instances.

## Practice-set score (kit grader)

| instance | theme | bytes | points (×1000) |
|----------|-------|-------|----------------|
| i001 | flat | 12,496 | 718,370 |
| i002 | rich | 51,852 | 705,539 |
| i003 | alpha | 106,593 | 674,693 |
| i004 | grey | 105,518 | 696,843 |
| i005 | flat | 16,552 | 742,251 |
| i006 | rich | 178,730 | 690,285 |
| i007 | alpha | 60,890 | 701,871 |
| i008 | grey | 24,897 | 714,158 |

**Total: 705,501 / 1,000,000** (house baseline `fixed-paeth 1.0.0`: 420,399). Every instance answered exactly.

## License

MIT — see [LICENSE](LICENSE).
