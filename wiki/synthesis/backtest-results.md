---
title: "Backtest results across the shortlist"
summary: "One table of the seven done backtests and what the pattern of results teaches."
sources: [trading/backtest-summary.md, trading/buffy-notes.md, trading/backtest-methods.md]
tags: [trading]
---

All results are from the 2026-12-29 summary. BTC-USD data is Binance, 2017-08-17 to 2026-12-28; TSLA daily is Yahoo from 2010-06-29. Every test uses 0.05% fee per side, 1 tick slippage, 1% risk per trade and a 1x notional cap. Buy and hold on BTC over the same window returned +1,044%.

| Rule page | Asset / TF | Trades | Win rate | Profit factor | Return | Max DD | Random pct | In-sample | Out-of-sample | Status |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [[btc-daily-outside-bar]] | BTC 1d | 137 | 76.64% | 1.53 | +14.89% | 4.20% | 96.0% | +7.34% | +7.04% | Holds so far |
| [[tsla-qullamaggie-partial-sell]] | TSLA 1d | 35 | 25.71% | 1.97 | +28.31% | 13.04% | 75.5% | +35.61% | -5.38% | Fails out-of-sample |
| [[macd-triple-divergence]] | BTC 4h | 271 | 45.39% | 0.85 | -13.50% | 20.88% | 66.5% | -15.11% | +1.90% | Fails |
| [[macd-triple-divergence]] | BTC 15m | 3272 | 34.63% | 0.60 | -96.56% | 96.62% | 44.0% | -90.26% | -64.69% | Fails |
| [[buy-every-day-control]] | BTC 1d | 1260 | 76.35% | 1.10 | +34.28% | 17.92% | 41.5% | +50.32% | -10.90% | Control |
| [[btc-1h-ema-adx-stoch-rsi]] | BTC 1h | 131 | 47.33% | 0.69 | -13.93% | 18.97% | 36.5% | -13.14% | -0.91% | Fails |

The TSLA row appears twice in the summary (two claim ids) but is one test. Eight other claims are blocked and not tested. See [[testable-rule]].

## What the pattern teaches

- The exit rule can carry a result. The buy-every-day control made +34.28% with the same exit, yet scored only the 41.5th percentile; see [[random-entry-control]].
- In-sample strength is not enough. The TSLA rule won +35.61% in-sample and lost out-of-sample; see [[out-of-sample-testing]].
- Costs kill high-frequency rules. See [[cost-aware-testing]].
- Multiple testing weakens even a 96th percentile; see [[multiple-testing]].
- The channel score reflects all of this; see [[channel-scoring]] and [[scoring]].

No result is investment advice. See [[backtest-summary]] and [[backtest-methods]].
