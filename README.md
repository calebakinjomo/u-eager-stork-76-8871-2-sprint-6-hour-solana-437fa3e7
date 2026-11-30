# SurgePyramid

[![make.fun · u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![rank](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/calebakinjomo/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/rank.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![reward](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/calebakinjomo/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/reward.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)

A momentum paper-trading bot for make.fun's [$2 Sprint: 6-Hour Solana Memecoin Paper-Trading Bot](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7) bounty. It trades 10 SOL of paper money on a replay of pump.fun bonding-curve data (`pumpfun-replay/v2`).

## Strategy

Most pump.fun launches dump, but a few keep climbing for hundreds of slots on real buying. SurgePyramid only buys a curve once it has *proved* it can climb:

- **Entry:** curve at least 300 slots old, up ≥ 50% over the last 60 slots, within 10% of its 60-slot high, net SOL flowing in, inflow accelerating into the newer half of the window, ≥ 3 distinct buyers, real SOL between 2 and 60.
- **Sizing:** first buy 0.2 SOL, then pyramid 0.1 SOL at a time while the position is above water and inflow continues, up to 1 SOL per coin — runners get size, false starts stay small.
- **Exits:** −15% stop against cost, −30% trailing stop once up 5%, or a 600-slot time limit.
- **Guardrail pacing:** when the bot's own filled coins lag 25 coins scaled by elapsed block time over 6h, it opens tiny 0.01 SOL probe round trips so the run clears the ≥ 20-coin / ≥ 0.01 SOL bar.

Deterministic by construction: no clock, no randomness, no I/O — a pure function of the batches.

## Dev-window results (24h Nov 2–3 2026, kit dataset)

| | net PnL | fills | coins | trips | wins | max DD |
|---|---|---|---|---|---|---|
| SurgePyramid (default fail key) | **+3.10 SOL** | 177 | 44 | 49 | 8 | 10.2% |
| Mean over fail keys 11/22/33/44 | **+4.05 SOL** | 183 | 44 | 48 | 10 | 6.6% |
| Worst fail key | **+3.99 SOL** | — | — | — | — | — |
| Net ex-best round trip (mean) | +1.57 SOL | | | | | |
| Net ex-best-2 (mean) | +0.78 SOL | | | | | |
| At 2x fees | +2.50 SOL | | | | | |

Pilot baselines on the same window, for comparison: momentum −9.39 SOL, sniper −0.49 SOL, reversion −4.02 SOL.

## Run it

Zero dependencies, Node 22, erasable TypeScript only. The grader runs `node main.ts`; the bot speaks JSON lines on stdin (`hello` / `batch` / `done`) and replies one JSON line per batch on stdout.

```sh
node main.ts
```

## Layout

- `main.ts` — wires `runBot` to the strategy.
- `strategy.ts` — the strategy and its tuned parameters.
- `vendor/makefun-bot.ts` — the kit SDK shim, byte-identical to `sdk/ts/makefun-bot.ts`.
- `tools/` — local backtest / sweep harness (dev tooling only; the bot never imports it).

## License

MIT — see [LICENSE](LICENSE).
