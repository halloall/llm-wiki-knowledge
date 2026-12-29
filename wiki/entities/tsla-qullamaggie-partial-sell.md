---
title: "TSLA Qullamaggie partial sell"
summary: "Qullamaggie-style partial sells on TSLA daily won in-sample but lost 5.38% out-of-sample in the 2026-12-29 test."
sources: [trading/backtest-summary.md, trading/buffy-notes.md, trading/backtest-methods.md]
tags: [trading]
---

**Test status (2026-12-29): tested, fails out-of-sample.** In-sample it looked strong, but the gain did not hold after the split.

- Source claim: 投机实验室. Claim ids `242f92a1d357b3f2` and `447493867ff60685`. They are duplicate excerpts from the same video with the same full rule set on TSLA daily, so they count as one test, not two. Both rows show the same numbers.
- Rule: Qullamaggie-style breakout/base, stop at day low, ADR cap, 3-5 day partial with breakeven, and a 10/20-day MA trailing exit. `rule_source: mixed`.
- Data: TSLA daily from Yahoo, starting 2010-06-29.
- Costs: 0.05% fee per side, 1 tick slippage, 1% risk per trade, 1x notional cap.

| Metric | Value |
| --- | --- |
| Trades | 35 |
| Win rate | 25.71% |
| Profit factor | 1.97 |
| Total return | +28.31% |
| Max drawdown | 13.04% |
| Random-entry percentile | 75.5% |
| In-sample return | +35.61% |
| Out-of-sample return | -5.38% |

Why it is not counted as a hold: the out-of-sample return is negative, and only 35 trades is a small sample; see [[out-of-sample-testing]]. The rule is `mixed`: the transcript states the breakout/base idea, stop at day low, ADR cap, partial with breakeven and the trailing exit, while exact lookbacks (60-day leg, 20-day base, 5th-bar partial, 10-day trail) are our plain readings. The result judges our reading as much as the creator's claim. See [[testable-rule]] and [[backtest-summary]].
