---
title: "Multiple testing"
summary: "The more claims you test, the more likely one looks good by luck, so the bar must rise with the number of tries."
sources: [trading/buffy-notes.md, trading/backtest-methods.md, trading/scoring.md]
tags: [trading]
---

Multiple testing is the main trap in backtesting. When you try many rules, timeframes, windows and parameters, one lucky-looking result becomes more likely. To keep the count honest, merge repeated claims before counting tests; see [[counting-one-idea-once]] and [[claim-merging-keys]].

Our project tested 7 of 15 shortlist claims. Two are duplicate excerpts from one video, so they count as one test. No multiple-testing correction was applied to the backtest table. Buffy's notes put it plainly: with 7 claims tested, a 96th percentile is really about the 72nd.

The scoring rules do apply a correction. Let $N$ be the number of done rows with a random-control percentile. For a raw percentile $p$:

$$p_{adj} = \max(0, 1 - N(1 - p))$$

This is a Bonferroni-style correction on the upper-tail probability. Each extra test makes the adjusted percentile smaller. See [[channel-scoring]] and [[scoring]].

The two [[macd-triple-divergence]] claims also had many earlier robustness variants, which makes a lucky result more likely. Even the strongest result, [[btc-daily-outside-bar]], is a screening clue that needs out-of-sample and forward checks. See [[out-of-sample-testing]] and [[backtest-methods]].

Later project state (2026-12-29): 138 specs = 68 done, 5 no signal and 65 blocked; the multiple-testing count in the scorecard is **N = 68**, and each extra rule tested lowers every adjusted percentile. See [[judging-a-backtest]].
