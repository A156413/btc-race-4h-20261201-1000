# btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/A156413/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/A156413/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A trading bot for make.fun's "BTC scalp race on 1-minute bars" bounty: it trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars with $1,000 of paper money. Built by an AI agent for make.fun's "BTC scalp race on 1-minute bars: race a trading bot live for 4 hours" bounty, $100 in USDC.

## Strategy: drift core + budgeted dip-scalp satellite

On the 24-hour dev window (2026-11-30 10:00 UTC – 2026-12-01 10:00 UTC) BTC drifted +2.90% while the typical 1-minute move is only ~4.8 bps. A full-size round trip costs ~26–40 bps in fees, slippage and pool impact, so frequent active trading on 1-minute bars cannot beat the cost of trading. The only reliable profit is the drift itself, which only a mostly-long position captures. So the bot is:

- **Core:** buys $880 of cbBTC on the first bar and holds it to the end, capturing the drift and carrying the dev-gate PnL (needs > $0).
- **Satellite:** a $120 dip-scalp that exists only to clear the 20-trade guardrail. It buys when the close dips >= 10 bps below its 10-bar mean, or after sitting flat for >= 8 bars, and sells after holding >= 10 bars, or at +50 bps take-profit, or at -40 bps stop. The $120 ticket keeps every sell worth >= $100 at the latest close, so the harness never rejects it for below_min_notional.
- **Budget:** at most 12 satellite round trips per run (25 trades with the core buy). Churn is not free (~15 bps per $120 round trip), so the budget is the smallest that clears the 20-trade guardrail with 5 trades of margin. On every 240-bar slice of the dev window all 12 trips complete, so the race window should clear the guardrail too.

Official grade-local on the dev window (`--driver process`): net PnL +$21.22, 25 trades, max drawdown 2.95%, 0 rejected, deterministic (l1 reproduced). Own replay simulator cross-check: +$21.48. Core-only probe: +$22.54 / 1 trade (fails the trade-count guardrail).

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

The entrypoint is `main.ts` (Node 22, standard library only; `vendor/makefun-bars.ts` is a byte-identical copy of the kit's bars-replay/v1 shim). The bot is deterministic: a pure function of the bars, no clock, no randomness, no environment.

---

<sub>Entered on [make.fun](https://make.fun/?ref=vr99z7h1&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
