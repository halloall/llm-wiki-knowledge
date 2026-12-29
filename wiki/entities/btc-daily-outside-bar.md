---
title: "BTC daily outside bar"
summary: "A BTC daily outside bar with next-open entry and an ATR stop is the only tested claim that held up, as of 2026-12-29."
sources: [trading/backtest-summary.md, trading/buffy-notes.md, trading/backtest-methods.md]
tags: [trading]
---

**Test status (2026-12-29): tested and holds so far.** It is the only claim that holds up in the tests so far.

- Source claim: 投机实验室. Claim id `93f4fb89a10d5b58`.
- Rule: BTC daily outside bar, entry at next open, stop from ATR.
- Data: BTC-USD from Binance, 2017-08-17 to 2026-12-28, daily. `rule_source: mixed`.
- Costs: 0.05% fee per side, 1 tick slippage, 1% risk per trade, 1x notional cap.

| Metric | Value |
| --- | --- |
| Trades | 137 |
| Win rate | 76.64% |
| Profit factor | 1.53 |
| Total return | +14.89% |
| Max drawdown | 4.20% |
| Random-entry percentile | 96.0% |
| In-sample return | +7.34% |
| Out-of-sample return | +7.04% |

Buy and hold over the same BTC window returned +1,044%. The rule beat 96 of 100 random-entry runs with the same trade count and hold times; see [[random-entry-control]]. After multiple-testing adjustment across 7 claims, Buffy's notes put that 96th percentile at about the 72nd. See [[multiple-testing]].

The rule is `mixed`: where the transcript left a detail open, the spec used a plain reading, so the test judges that reading as much as the creator's version. See [[backtest-methods]] and [[backtest-summary]].
