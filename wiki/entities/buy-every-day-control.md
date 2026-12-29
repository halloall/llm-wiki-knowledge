---
title: "Buy-every-day control"
summary: "A buy-every-day benchmark with the same stop and target shows the exit rule drove the result, not the daily entry."
sources: [trading/backtest-summary.md, trading/buffy-notes.md, trading/backtest-methods.md]
tags: [trading]
---

**Test status (2026-12-29): tested, used as a control.** It is not a strategy claim; it is a benchmark.

- Source claim: 投机实验室. Claim id `df5415f05762e4e7`.
- Rule: buy every day with the same stop and target as the tested daily rule. `rule_source: mixed`.
- Data: BTC-USD from Binance, 2017-08-17 to 2026-12-28, daily.
- Costs: 0.05% fee per side, 1 tick slippage, 1% risk per trade, 1x notional cap.

| Metric | Value |
| --- | --- |
| Trades | 1260 |
| Win rate | 76.35% |
| Profit factor | 1.10 |
| Total return | +34.28% |
| Max drawdown | 17.92% |
| Random-entry percentile | 41.5% |
| In-sample return | +50.32% |
| Out-of-sample return | -10.90% |

Lesson: the profit factor of 1.10, the 76% win rate and the +34.28% return came from the exit rule, not the daily entry. Against random entries the result is only the 41.5th percentile, so it is not evidence of an edge. See [[random-entry-control]].

The out-of-sample return is -10.90%, so the gain was concentrated in-sample; see [[out-of-sample-testing]]. Compare with [[btc-daily-outside-bar]]. See [[backtest-summary]].
