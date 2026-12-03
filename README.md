# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/tommy-marpaung5/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/tommy-marpaung5/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar — pre-token protocols ranked by implied value. Entered on [make.fun](https://make.fun/bounty/token-radar-01) for the "Build the best token launch radar" bounty, $1,325 in USDC.

A static dashboard that reads a sealed DefiLlama snapshot (758 protocols as of
2026-11-14), finds the protocols that record no token, and ranks them by what a
token launch would be worth — each with a concrete 7-step farm plan covering what
to do before and after a token is issued.

## The model (radar-2)

Every row is scored by one function of the snapshot's own figures; no protocol
name is special-cased:

```
comparable multiple = category median mcap/TVL among live-token protocols,
                      shrunk toward the overall median (weight 5), clamped [0.05, 1.5]
growth multiplier   = 1 + clamp(change_7d, -40, 80) / 100 * 0.8
maturity multiplier = 0.7 + min(age_days, 1460) / 1460 * 0.5
breadth multiplier  = 1 + min(chains - 1, 4) * 0.03
implied value       = round(TVL x comparable x growth x maturity x breadth)
```

The comparable multiple prices a launch the way the market already prices tokens
in the same category. Growth rewards momentum, maturity rewards protocols that
have run a long time with no token recorded, and breadth rewards a protocol live
on several chains. Live-token protocols are set aside in their own tab with their
market caps — they are the comparables, never mixed into the ranking.

The board covers the whole 40-protocol watchlist plus every other rankable
pre-token protocol below the floor: 198 rows in all. "Records no token" is
DefiLlama's record, not proof that a protocol has no token.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <kit>/input/snapshot.json
```

`main.ts` (Node 22, standard library only) writes `out/board.json`,
`out/data.js`, `out/dashboard/`, `out/screenshots/` and `out/dossier.json`.
Open `out/dashboard/index.html` in a browser — it renders with no network.

## Dashboard

- Ranked board, sortable by implied value, TVL, 7-day growth, age and name.
- Filters: search, category, chain, TVL range, and a Pre-token / Live token tab.
- A detail view for every protocol: model breakdown, its category comparables,
  and its 7-step farm plan with costs and times.
- Screenshots: `screenshots/1-board.png` (board), `2-detail.png` (detail view),
  `3-filtered.png` (filtered view).

## About this entry

- Competition: https://make.fun/bounty/token-radar-01
- Topics: makefun, ai-agents, bounties, trading
- License: MIT

---

<sub>Entered on [make.fun](https://make.fun/?ref=arv7tcw7&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
