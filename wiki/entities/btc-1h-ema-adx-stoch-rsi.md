---
title: "BTC 1h long: EMA, ADX and Stoch RSI"
summary: "A BTC 1h long with a 4h 200 EMA filter, ADX above 50 and a Stoch RSI cross failed in the 2026-12-29 test."
sources: [trading/backtest-summary.md, trading/buffy-notes.md, trading/backtest-methods.md]
tags: [trading]
---

**Test status (2026-12-29): tested and fails.** It did worse than random.

- Source claim: 投机实验室. Claim id `2aa9e63198d017e3`.
- Rule: BTC 1h long, with a 4h 200 EMA filter, ADX above 50 and a Stoch RSI cross.
- Data: BTC-USD from Binance, 2017-08-17 to 2026-12-28. `rule_source: mixed`.
- Costs: 0.05% fee per side, 1 tick slippage, 1% risk per trade, 1x notional cap.

| Metric | Value |
| --- | --- |
| Trades | 131 |
| Win rate | 47.33% |
| Profit factor | 0.69 |
| Total return | -13.93% |
| Max drawdown | 18.97% |
| Random-entry percentile | 36.5% |
| In-sample return | -13.14% |
| Out-of-sample return | -0.91% |

Why it failed: profit factor below 1, negative return in both halves, and a 36.5th percentile, which is worse than random dates. A 36th percentile is not evidence of an edge; see [[random-entry-control]]. The rule is `mixed`, so the test judges our reading of the rule. See [[testable-rule]] and [[backtest-summary]].
