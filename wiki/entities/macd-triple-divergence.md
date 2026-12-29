---
title: "MACD triple divergence"
summary: "MACD triple divergence from 投机实验室 failed on BTC 15m and 4h in the 2026-12-29 tests."
sources: [trading/backtest-summary.md, trading/buffy-notes.md, trading/backtest-methods.md]
tags: [trading]
---

**Test status (2026-12-29): tested and fails** on both timeframes.

- Source claim: 投机实验室.
- Data: BTC-USD from Binance, 2017-08-17 to 2026-12-28. `rule_source: mixed`.
- Costs: 0.05% fee per side, 1 tick slippage, 1% risk per trade, 1x notional cap.

| Claim | Timeframe | Trades | Win rate | Profit factor | Total return | Max drawdown | Random percentile | In-sample | Out-of-sample |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0ea51420353dde27 | 15m | 3272 | 34.63% | 0.60 | -96.56% | 96.62% | 44.0% | -90.26% | -64.69% |
| a5db66a995619ea6 | 4h | 271 | 45.39% | 0.85 | -13.50% | 20.88% | 66.5% | -15.11% | +1.90% |

Why it failed:

- The 15m version lost almost all equity. Many trades plus fees and slippage make a cost trap; see [[cost-aware-testing]].
- The 4h version lost less but still had profit factor below 1. Its 66.5th percentile is only above random, not an edge, and the 15m percentile of 44.0 is below random.
- Both MACD claims had a separate rule card with many earlier robustness variants, so a lucky result is more likely. See [[multiple-testing]].
- The rule is `mixed`, so the result judges our reading as much as the creator's version. See [[testable-rule]].

See [[backtest-summary]] and [[backtest-methods]].
