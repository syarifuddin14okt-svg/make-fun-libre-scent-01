[![make.fun · u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e](https://make.fun/badge/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e.svg)](https://make.fun/bounty/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e) [![rank](https://make.fun/badge/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e/syarifuddin14okt-svg/make-fun-libre-scent-01/rank.svg)](https://make.fun/bounty/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e/leaderboard) [![reward](https://make.fun/badge/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e/syarifuddin14okt-svg/make-fun-libre-scent-01/reward.svg)](https://make.fun/bounty/u-goldbars-kitchen-perfumery-an-inspired-by-libre-d56d791e)

# Kitchen Perfumery: An Inspired-by Libre Recipe

> Libre-inspired kitchen perfume (10 g bottle)
> Top: lavender oil 0.25 g, mandarin oil 0.20 g, blackcurrant bud absolute 0.03 g, petitgrain oil 0.10 g.
> Heart: lavender oil 0.20 g, orange blossom absolute 0.12 g, jasmine absolute 0.08 g.
> Base: white musk accord 0.25 g, vanilla absolute 0.15 g, cedarwood oil 0.08 g, ambroxan/amber accord 0.04 g (kitchen-safe ambergris substitute).
> Add perfumer's alcohol 8.50 g. Stir, seal, macerate 14 days in the dark, shaking daily; rest 48 hours, then bottle.
> Safety: patch-test on inner elbow for 24 hours; stop if irritated. Inspired-by only, not the proprietary formula.

Character count: 608 (gate: 1-800 chars, multi-line allowed).

## Why it wins

Every note from the brief appears in its layer with an exact gram weight, the fragrance load plus alcohol totals a tidy 10 g beginner bottle, ambergris is swapped for a kitchen-safe ambroxan/amber accord, and maceration plus a patch-test note make it actually makeable at home.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/test-libre-scent node main.ts
cat /tmp/test-libre-scent/entry.txt
```

`main.ts` (Node 22, standard library only) validates the entry against the gate, writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), then reads it back and verifies it matches exactly.
