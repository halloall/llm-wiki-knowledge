---
title: "Why most spoken trading rules fail after costs"
summary: "In a 188-spec sample most rules scored near or below the fee line, so check the random-entry percentile, not one big return."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md, https://github.com/halloall/youtube-trading-credibility/blob/main/data/backtest/summary.json]
tags: [trading]
---

Spoken and written trading rules often sound profitable because the speaker shows one return, not the distribution of results. In a sample of **188 rule specs**, most rules scored near or below the fee line. A few big winners were rare.

## What the sample showed

- Most rule specs ended near or below the **fee line**: the level where return after fees and slippage is zero or negative.
- A small number of specs produced large positive returns (winners were rare) while the rest sat near or below zero.
- One big number says little about the next rule. A summary average can be pulled up by a few outliers, so look at the whole distribution.

## How to read a single backtest number

1. Check costs first. Is the result net of the fee per side and adverse slippage? See [[cost-aware-testing]].
2. Check the **random-entry percentile**, not the raw return. A high return can come from the exit rule or a lucky market move. Compare with 200 random-entry runs that match trade count, hold time, side mix and stop fractions. See [[random-entry-control]].
3. Count the trades. A big return on a handful of trades is not evidence; the project requires at least 20 trades. See [[judging-a-backtest]].
4. Adjust for the number of rules tested. Testing many rules makes a lucky high percentile more likely. See [[multiple-testing]].
5. Check out-of-sample. A result must survive the later part of the data. See [[out-of-sample-testing]].

## Lesson

Treat a single big backtest number with care. Check the random-entry percentile, not the raw return. Most rules fail after costs, and the rare big winner is a reason to look harder, not to trust the number. See [[what-survives-costs]] for the traits of rules that pass at both fee levels.
