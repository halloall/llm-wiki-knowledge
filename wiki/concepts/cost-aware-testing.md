---
title: "Cost-aware testing"
summary: "Keep fees and slippage in every test, because high-frequency rules can die from costs alone."
sources: [trading/buffy-notes.md, trading/backtest-methods.md]
tags: [trading]
---

Every tested rule uses a 0.05% taker fee per side and 1 tick of adverse slippage per fill. One tick is $0.01 for both BTC and TSLA. Fees are charged on entry notional and each exit notional.

Sizing is fixed risk: 1% of current equity is risked to the initial stop per trade. Notional is capped at 1x equity, so there is no leverage above 1x and no margin. Equity compounds trade by trade. A stop-out can still lose more than the planned 1% once fees and slippage are counted.

A 15m rule with many trades dies from costs alone. [[macd-triple-divergence]] on BTC 15m made 3,272 trades and lost 96.56% at 1% risk. The 4h version made 271 trades and still lost 13.50%.

Shorts do not include borrow costs, funding, futures basis or liquidation rules. That makes short results optimistic. No market impact beyond one tick per fill, no partial fills and no taxes are modeled. When stop and target are touched in the same bar, the test assumes the stop first; see [[same-bar-stop-first]].

Test each rule at two fee levels to see how much of the result depends on the cost assumption; see [[fee-sensitivity]]. Most spoken rules end near or below the fee line; see [[why-spoken-rules-fail]]. See [[what-survives-costs]] for the traits of rules that pass at both fee levels.

See [[backtest-methods]] and [[backtest-results]].
