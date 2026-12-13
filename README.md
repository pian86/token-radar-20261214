# Token Radar

[![make.fun](https://img.shields.io/badge/make.fun-bounty-3ddc97)](https://make.fun/bounty/token-radar-01)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![node](https://img.shields.io/badge/node-%3E%3D22.18-green)](https://nodejs.org)

A token launch radar for the [make.fun bounty "Build the best token launch radar"](https://make.fun/bounty/token-radar-01) ($1,325 USDC, 10 places paid).

It reads a sealed snapshot of every protocol DefiLlama tracks, works out which ones still record no token and are not a wrapped or staked product of one that trades, ranks them by what their launch would be worth, and hands in a web dashboard with the board, a detail view for each protocol, and the steps to farm it.

## Result

- **178 pre-token protocols ranked** — the 40-protocol watchlist fully covered, plus 138 pre-token protocols below the $50M floor.
- **Top pick: Veda** — implied value $157,946,130 (TVL $1.56B, Onchain Capital Allocator).
- **Total implied value: $1.19B** across the board.
- **Model: radar-2**, fitted from the snapshot itself (see below).

## The model

Implied value is one function of the snapshot's own figures — no protocol name is special-cased:

```
implied = round( tvl_usd × multiple × launch_odds × growth_mult × maturity_mult )
```

- **multiple** — the median market-cap-to-TVL ratio of the launched protocols in the same category (five or more launched peers), else the global median 0.2138. Fitted from the snapshot's own launched protocols.
- **launch_odds** — a logistic model of "has a token", fitted on all 758 protocols in the snapshot (log TVL, age, winsorised 7-day change, chain count, category). Held-out AUC **0.794** on a 20% split by slug hash. A cross-sectional proxy for launch likelihood, not a prediction of a date.
- **growth_mult** = 1 + clamp(change_7d, −60, 120) / 100 × 0.5
- **maturity_mult** = 0.6 + min(age_days, 1095) / 1095 × 0.4 (age unknown: 365 days)
- Odds are clamped to 0.05–0.95, so no row is ever worthless or certain.

A protocol is **pre-token** when its snapshot entry records no market cap, no CoinGecko id and no symbol. **Wrapped, staked and bridged products** of one that trades are excluded: Bridge, Canonical Bridge, Liquid Staking, Liquid Restaking, Restaked BTC and CEX categories; a wrapped, staked or staking word in the name; an exchange name at the start; a version marker at the end. Protocols above the $50M floor that the house left off the watchlist stay off the board. Every row carries a 7-step farm plan derived from its own category, chains, TVL and age, with costs and times.

## Run it

Node 22.18 or later, standard library only — no dependencies to install.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

This writes `out/board.json` (the ranked board), `out/data.js` (the dashboard's data), `out/dashboard/` (the static page), `out/screenshots/` (the three screenshots) and `out/dossier.json` (the summary the judge reads).

Open `out/dashboard/index.html` in a browser. Search, filter by category, sort by rank / TVL / 7-day change / age / launch odds / implied value, switch to the live-token view, and select any row for its model breakdown and farm plan. The page recomputes each row from its own figures and checks the number `board.json` carries.

## Layout

```
main.ts                  entry program (Node 22, stdlib only)
lib/model.ts             the radar-2 model, the board builder, the farm plans
dashboard/index.html     the dashboard page
dashboard/app.css        the dashboard theme
dashboard/app.js         the dashboard logic (renders board, detail, farm plans)
vendor/makefun-board.ts  the kit's dossier library, byte for byte
screenshots/             1-board.png, 2-detail.png, 3-filtered.png
```

## Data

The sealed snapshot is the kit's `input/snapshot.json`: 758 protocols at or above $5,000,000 of TVL as of 2026-11-14, from the DefiLlama protocol index, 40 on the watchlist. Every row traces to it; no entries are invented.

## Honest note

Implied value is a model, not a price and not a promise of a launch. The launch-odds model separates launched from pre-token protocols with held-out AUC 0.794 — useful, not certain. The field for this bounty is large and the top entries are strong; this radar is a defensible, fully reproducible answer, not a guaranteed win.

## License

MIT. See [LICENSE](LICENSE).
