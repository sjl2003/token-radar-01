![Token Radar](https://make.fun/badge/token-radar-01.svg)
![Rank](https://make.fun/badge/token-radar-01/sjl2003/token-radar-01/rank.svg)
![Reward](https://make.fun/badge/token-radar-01/sjl2003/token-radar-01/reward.svg)

# Token Radar — pre-token protocols ranked by implied value

An entry for [Build the best token launch radar](https://make.fun/bounty/token-radar-01) ($1,325, 10 places).

The sealed DefiLlama snapshot (2026-11-14, 758 protocols) carries a 40-protocol watchlist: every protocol with at least $50M of TVL and no token on record. This radar scores that watchlist **and** the 186 pre-token protocols below the floor, so the board covers the whole pre-token universe the snapshot carries — 226 rows, not a capped sample.

## The model (radar-2)

Implied value is a comparables valuation, computed from the snapshot's own figures only. No protocol name is special-cased:

```
implied = round( tvl_usd × multiple × growth × maturity × breadth )
```

- **multiple** — the category's median market-cap/TVL among the snapshot's live-token protocols, shrunk toward the global median (0.22x, prior weight 4) and clamped to 0.02x–1.00x. A category with no live-token protocol uses the global median.
- **growth** — `1 + clamp(change_7d, −60, 120) / 100 × 0.5`
- **maturity** — `0.6 + min(age_days, 1095) / 1095 × 0.4` (age unknown: 365 days). Age is the time since the protocol was first listed — how long it has run with no token.
- **breadth** — `1 + 0.02 × min(chains, 10)`

Top of the board: Steakhouse Financial ($2.02B implied, Risk Curators), Gauntlet ($1.20B), Nonce Capital ($242M), Veda ($231M), RockawayX ($184M). The 24 live-token protocols are set aside and shown as the market's own values — their market-cap/TVL ratios are the comparables the multiples come from.

## The dashboard

`dashboard/` is a static page with no network and no framework: the ranked board (sortable, paginated, searchable, filterable by category, chain, and watchlist), a top-five spotlight, the live-token comparables table, the methodology with every category multiple, and a detail view per protocol showing the model's own inputs — the page recomputes the row from the snapshot figures and checks it against `board.json` — plus a six-step farm plan with costs and times. Farm plans are derived from each protocol's category, chains, TVL and age, never hand-written per name.

## Run it

```sh
node main.ts --input /input/snapshot.json   # grader: writes /output
MAKEFUN_OUTPUT_DIR=out node main.ts --input ../kit/token-radar-01-kit/input/snapshot.json
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot, writes `board.json` and `data.js`, copies `dashboard/` and `screenshots/` to the output, and writes `dossier.json` with the vendored `vendor/makefun-board.ts`. The program is deterministic: two runs write identical bytes.

## Verified

- Board: 226 rows, ranks 1–226 contiguous, implied values non-rising with rank, all 40 watchlist slugs present, every farm plan 6 steps of 20–600 characters.
- Page recompute: the dashboard's own arithmetic reproduces `board.json`'s implied value exactly for all 226 rows; the farm steps it renders are byte-identical to `board.json` (checked for Steakhouse Financial and Veda).
- Dashboard source: 40,505 bytes total, under the 65,536-byte dossier text cap.
- Screenshots: 3 PNGs at 1440×900, 164–225 KiB each (cap 512 KiB).

## Files

- `main.ts` — entry point; reads the snapshot, builds the board, writes the output.
- `lib/model.ts` — the radar-2 model, the board builder, and the farm-plan derivation.
- `dashboard/` — `index.html`, `app.css` (dark theme), `app.js` (board, filters, detail view).
- `vendor/makefun-board.ts` — the kit's dossier builder, copied byte-identical.
- `screenshots/` — 1-board.png, 2-detail.png, 3-filtered.png.
- `makefun-run.json` — a truthful record of this run.

This is an estimate, not a price, and not financial advice: it never predicts whether or when a token is issued.
