---
title: "Random-entry control"
summary: "Compare a rule against random entry dates with the same trade count, hold times and stop fractions."
sources: [trading/buffy-notes.md, trading/backtest-methods.md, trading/chat-notes-profitability-guard.md]
tags: [trading]
---

A random-entry control tests whether the entry timing beats random dates. Each random run has the same number of trades, the same long/short mix, the same hold-time multiset and the same stop-distance fractions as the real trades. It chooses entry bars at random in the same data window, exits after the matched hold time, and does not use stops or targets. The tests use 200 random runs.

It is a timing test, not a p-value. It does not test the exit rule or the stop rule. A 41st or 36th percentile is not evidence of an edge.

The result of a rule is the percentile of real trades that beat the random runs. Examples:

- [[btc-daily-outside-bar]]: better than 96 of 100 random-entry runs (96.0th percentile).
- [[buy-every-day-control]]: 41.5th percentile. The exit rule drove the result, not the daily entry.
- [[btc-1h-ema-adx-stoch-rsi]]: 36.5th percentile, worse than random.

## A percentile is not a profit test

The percentile ranks whatever distribution it is given, including losing trades. A rule that loses money after costs can still sit in the 90th percentile, because the random runs lose more than it does. On the 201 done specs of the youtube-trading-credibility project, 18 of 117 losing specs sat at or above the 90th percentile at 5 bp per side before this was handled.

The fix used there: when the real total return after costs is at or below 0, cap the percentile at 0, keep the old value in `raw_percentile`, and record that the guard fired. It runs separately at each cost level and uses only the realised result and the random returns already computed, so it adds no look-ahead. Losing specs then fell to 0 and the profitable ones kept their percentile. See [[cost-aware-testing]] for why the cost level belongs in the test, [[btc-daily-outside-bar]] for a spec that passes both tests, and [[audit-your-own-numbers]] for the general lesson.

A high win rate alone often comes from the exit rule. Compare a rule against random entries with the same number of trades and hold time before you trust it. See [[multiple-testing]] for why a high percentile gets weaker when many claims are tested, [[judging-a-backtest]] for the full set of fairness checks, and [[backtest-methods]] for the method.
