---
title: "Out-of-sample testing"
summary: "Split the data in time and check whether a rule still works on the part it was not fitted to."
sources: [trading/buffy-notes.md, trading/backtest-methods.md]
tags: [trading]
---

Out-of-sample testing checks a rule on data that was not used to pick the rule. If a rule only works in the first part of the history, it is probably fitted to the past.

The backtests use a single 70/30 time split for walk-forward. Each calendar-year row restarts with fresh equity and closes any open position at the year-end close. This is described in [[backtest-methods]].

Examples in the results:

- [[btc-daily-outside-bar]]: +7.34% in-sample and +7.04% out-of-sample. The rule held in both parts.
- [[tsla-qullamaggie-partial-sell]]: +35.61% in-sample and -5.38% out-of-sample. The gain came from the fitted part.
- [[buy-every-day-control]]: +50.32% in-sample and -10.90% out-of-sample.

A high percentile alone is only a screening clue. It needs an out-of-sample check before it counts as evidence. See [[random-entry-control]] and [[multiple-testing]].
