# Six-Hour Trend Gate — Clean Hourly Solana paper-trading bot

[![make.fun bounty](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)
[![make.fun rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/anjayammar74-ship-it/makefun-clean-solana-191/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)
[![make.fun reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/anjayammar74-ship-it/makefun-clean-solana-191/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)

Deterministic paper-trading bot for the make.fun `solana-bars-1h` template
(hourly bars, ranked by net PnL, must beat the buy-and-hold baseline).
It opens a small 3%-per-symbol probe, then rebalances every 6 hourly bars
into symbols passing two trend checks at once: close above its 18-bar EMA
and blended 4h/12h momentum above +0.5%. Gross exposure is capped at 80%
of equity (20% per symbol), weighted by momentum per unit of volatility.
Hourly -3% hard stop and -4% trailing stop cut losers between rebalances,
with a 6-bar cooldown before re-entry. No clock, randomness, network, or
environment reads: two runs produce byte-identical action logs.

Run locally (Node 22.18+; speaks the bars-replay/v1 line protocol on
stdin/stdout):

```sh
node main.ts
```

Grade on the kit's dev window with the make.fun CLI:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

Bounty: https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413
