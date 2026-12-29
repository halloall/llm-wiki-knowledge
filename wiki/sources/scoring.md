---
title: "Scoring rules, Phase 5"
summary: "The formal scoring rules that turn backtest rows into claim scores and channel bands."
sources: [trading/scoring.md]
tags: [trading]
---

**What it claims:** it defines the scoring rules before any scorecard code or list is published. Generated scorecards are outputs only and must never be edited by hand.

**Evidence:** it defines:
- What counts as a tested claim: `status: done`, its own spec, at least 20 trades, and not a later duplicate in the same test set.
- The multiple-testing correction $p_{adj} = \max(0, 1 - N(1 - p))$.
- The per-claim score from five weighted components: profit factor 25%, total return 20%, max drawdown 15%, adjusted percentile 25%, out-of-sample return 15%.
- The trade-weighted channel score and a duplicate-rule penalty of 5 points per repeat, capped at 20.
- Band thresholds: black below 40; red at 65 or more with at least 2 winning claims; gray when there are fewer than 3 tested claims or fewer than 100 trades, or when the score is 40 to 65 or fewer than 2 winning claims.

**Limits:** the document defines rules only. No red or black list is published by that phase, and no site is built in that phase. It does not itself contain the 投机实验室 result; see [[buffy-notes]] and [[channel-scoring]].
