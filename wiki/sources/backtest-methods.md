---
title: "Backtest methods and honest limits"
summary: "The method document behind the backtests: multiple testing, mixed rules, same-bar stop-first, fees, sizing and data limits."
sources: [trading/backtest-methods.md]
tags: [trading]
---

**What it claims:** it explains how the shortlist backtests are produced and what they do not prove.

**Evidence and rules:**
- Of 15 shortlist claims, 7 were tested and 8 were blocked (5 for missing rule detail, 3 for missing data). The two Qullamaggie specs are duplicate excerpts from one video, so they are one test.
- No multiple-testing correction is applied to the table. A 96th percentile is a screening clue, not proof.
- The random-entry control is a timing test. It matches trade count, long/short mix, hold times and stop fractions, and does not use stops or targets. It does not test the exit or stop rule.
- Every spec is `quoted`, `inferred` or `mixed`. Mixed and inferred rules are our reading of the creator's words.
- Same-bar stop-first: when a stop and target are both touched in one bar, the stop is assumed hit first.
- Costs: 0.05% fee per side, 1 tick ($0.01) slippage per fill, 1% risk per trade, 1x notional cap, no leverage. Shorts exclude borrow, funding and liquidation rules.
- Walk-forward is a single 70/30 time split. Each calendar year restarts with fresh equity.
- Only stored OHLCV is used. Blocked claims list the missing data or rule detail.

**Limits:** this is a shortlist of 7 tested claims, not a clean independent sample. Results do not predict future returns and are not investment advice.

**Pages it supports:** [[multiple-testing]], [[random-entry-control]], [[cost-aware-testing]], [[testable-rule]], [[same-bar-stop-first]], [[out-of-sample-testing]] and the rule pages.
