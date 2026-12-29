---
title: "Random-entry control"
summary: "Compare a rule against random entry dates with the same trade count, hold times and stop fractions."
sources: [trading/buffy-notes.md, trading/backtest-methods.md]
tags: [trading]
---

A random-entry control tests whether the entry timing beats random dates. Each random run has the same number of trades, the same long/short mix, the same hold-time multiset and the same stop-distance fractions as the real trades. It chooses entry bars at random in the same data window, exits after the matched hold time, and does not use stops or targets. The tests use 200 random runs.

It is a timing test, not a p-value. It does not test the exit rule or the stop rule. A 41st or 36th percentile is not evidence of an edge.

The result of a rule is the percentile of real trades that beat the random runs. Examples:

- [[btc-daily-outside-bar]]: better than 96 of 100 random-entry runs (96.0th percentile).
- [[buy-every-day-control]]: 41.5th percentile. The exit rule drove the result, not the daily entry.
- [[btc-1h-ema-adx-stoch-rsi]]: 36.5th percentile, worse than random.

A high win rate alone often comes from the exit rule. Compare a rule against random entries with the same number of trades and hold time before you trust it. See [[multiple-testing]] for why a high percentile gets weaker when many claims are tested, [[judging-a-backtest]] for the full set of fairness checks, and [[backtest-methods]] for the method.
