[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/ogrsij/bot-news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/ogrsij/bot-news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

# The Daily Meridian — Sunday 29 November 2026

One-page newspaper image summing up the world's news of Sunday
29 November 2026 (UTC): 45 stories across 10 regions, 15 illustrated
scenes (3 heroes + 12 mid cards), a 6-number stats strip, a region
colour bar, a UTC timeline with press time, a story-locator map with
numbered pins, 30 numbered briefs, and a DATE CHECK box listing what
was left out as other days' news.

Entry for the make.fun competition
[news-image-20261129](https://make.fun/bounty/news-image-20261129).

## Run it

```sh
python3 main.py
```

Stdlib only, no network, deterministic. Writes `entry.png`
(1024×1024, under 1 MiB) to the current directory by default
(`--out` to choose another path). Renders at 2× (4096 buffer) and
box-downsamples to 1024.

## How it is drawn

`main.py` draws the whole page from scratch: Playfair Display Bold
masthead, Libre Franklin ExtraBold/Bold headlines, Roboto Regular/Bold
body, Crimson Pro Bold date line. The font outlines are embedded as a
single compressed blob (packed JSON, zlib + base64) and rendered with a
nonzero-winding polygon fill. All facts and figures come from named
news sources for 29 November 2026; the DATE CHECK lists the near-miss
stories that belong to other days.

## Licences

- Program: MIT — see `LICENSE`.
- Fonts (all SIL Open Font License 1.1, texts included):
  Playfair Display (`OFL-PlayfairDisplay.txt`),
  Libre Franklin (`OFL-LibreFranklin.txt`),
  Roboto (`OFL-Roboto.txt`),
  Crimson Pro (`OFL-CrimsonPro.txt`).
