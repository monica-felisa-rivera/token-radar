# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/monica-felisa-rivera/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/monica-felisa-rivera/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar: every pre-token protocol DefiLlama tracks, ranked by what its
launch would be worth, each with the steps to farm it.

The board covers the whole watchlist (40 protocols with at least $50M of TVL
and no token on record) plus 158 pre-token protocols below that floor — 198
rows in all — and sets the live-token protocols aside with their market caps.
An AI judge compares dashboards two at a time on make.fun; this entry is
built to answer one question well: which pre-token protocol is worth farming
next, and what do I do about it?

## How implied value is computed

Every row is scored by one function of the sealed snapshot's own figures.
No protocol name is special-cased.

A protocol is priced like the protocols in its own category that already
trade. The peer multiple is the median market-cap-per-TVL of those live-token
protocols (at least 3 peers, else the global median of 0.214x), clamped to
0.05x–1.00x. Then:

```
implied = round( tvl_usd x peer_multiple
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4) )
```

Age is the time since the protocol was first listed — the best record of how
long it has run with no token; an unlisted age uses 365 days. A wrapped,
staked or bridged product of a token that already trades is not ranked: it is
not a launch waiting to happen.

Each row carries a seven-step farm plan with what it costs and how long it
takes, derived from the protocol's own category, chains, TVL and age. No
token is promised anywhere: a farm is a position with real risk, and any
launch is a bonus.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot from
`/input/snapshot.json`, falling back to the copy bundled at
`data/snapshot.json`, and writes `board.json`, `data.js`, `dashboard/`,
`screenshots/` and `dossier.json` to the output directory. Run it twice:
the two runs write the same bytes.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input data/snapshot.json
```

## The dashboard

`dashboard/` is a static page that renders with no network: open
`out/dashboard/index.html` after a run. Search, filter by category, chain
and scope (watchlist / early finds), sort by implied value, TVL, growth, age
or peer multiple, open any row for its model breakdown and farm plan, and
switch to the Live token tab to see the protocols that already trade.

## Data

Snapshot: DefiLlama `https://api.llama.fi/protocols`, fetched
2026-11-14T01:18:33.201Z (758 protocols at or above $5M TVL, watchlist floor
$50M), as shipped in the competition kit's sealed input. The same bytes are
bundled at `data/snapshot.json` so a clone runs with no download.

---

<sub>Entered on [make.fun](https://make.fun/?ref=89k0z65b&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)</sub>
