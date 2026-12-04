# One Day, Six Stories — Thursday 3 December 2026

[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/c/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/Klowor2002/news-image-20261203/rank.svg)](https://make.fun/c/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/Klowor2002/news-image-20261203/reward.svg)](https://make.fun/c/news-image-20261203)

A code-drawn front page summing up the world's news of **Thursday 3
December 2026**, built for the [make.fun competition](https://make.fun/c/news-image-20261203)
"Sum up 3 December's world news in one image".

## The day, in six stories

| Story | What happened (as reported on 3 Dec 2026) |
|---|---|
| Kyiv mall strike | Russian strike on a shopping centre in Obolon, Kyiv, kills at least 4 on Thursday morning (BBC / Reuters). |
| Tanker mine, Hormuz | Oil tanker explodes and burns after hitting a sea mine leaving the Strait of Hormuz (IRGC via Reuters). |
| India expands parliament | Rajya Sabha passes bills to enlarge the legislature and redraw the electoral map. |
| Nepal flood dead | 3,915 people missing since the August floods declared dead; total toll rises to 5,366 (BBC). |
| Bitcoin crashes | Bitcoin falls nearly 14% in a day; crypto market value drops below $2 trillion (Reuters). |
| Strongest El Nino | UN weather agency confirms this year's El Nino is the strongest since the 1950s. |

## How it works

`main.ts` (Node 22, standard library only) draws the whole front page
itself — an embedded 5x7 bitmap font plus flat pictograms, no image
generation, no network, no randomness — and writes a deterministic PNG
to `/output/entry.png`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Two runs produce byte-identical output (1024x1024, under 1 MiB).
The big date banner is the point: the judge's first criterion is naming
the day, so `THURSDAY 3 DECEMBER 2026` sits across the top in the
largest type on the page, with one panel per story below it.

## License

MIT — see [LICENSE](LICENSE).
