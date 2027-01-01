---
title: "Fee sensitivity: test at two cost levels"
summary: "Run each rule at two fee levels and treat a rule that only works at the lower fee as weak."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md, https://github.com/halloall/youtube-trading-credibility/blob/main/data/backtest/summary.json]
tags: [trading]
---

One basis point (bp) is 0.01% of the trade value. "Per side" means the fee is charged on entry and again on exit, so 5 bp per side costs about 0.10% for a round trip before slippage. The same rule can look profitable at a low fee and lose money at a realistic one. See [[cost-aware-testing]].

## Method

1. Run the same rule on the same data, timeframe, sizing and slippage at **5 bp per side** (the project default) and at **2 bp per side**. Change only the fee.
2. Report both results: net return, profit factor or win rate, trade count and the random-entry percentile. One fee level hides how much of the edge is left after costs.
3. Mark every rule whose sign changes between the two levels. A rule that is positive only at 2 bp depends on the fee assumption.

## What the fee-sensitivity run showed

- In the project's fee-sensitivity run, most weak edges only looked positive at the lower fee, 2 bp.
- **Six rules flipped from negative to positive at 2 bp.**
- None of those six flips changed any overall rating. A rating should move only on stronger evidence, not on a fee change.

## Lesson

Report results at two cost levels. A rule that only works at the lower fee is a weak rule. Do not promote a rule because it crosses zero under a cheaper assumption. It must hold at the higher fee, or the result is a cost artifact.

See [[judging-a-backtest]] for the full set of checks and [[testing-a-trading-rule]] for how rules are specified before a cost test. See [[what-survives-costs]] for the traits of 127 counted rules at 5 bp and 2 bp.

See [[intraday-long-rule-fails]] for two intraday long rules that lose at 5 bp and still lose at 2 bp.

Links: [docs/backtest-methods.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md), [docs/backtest-status.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md).
