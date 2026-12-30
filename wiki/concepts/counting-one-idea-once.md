---
title: "Count one idea once"
summary: "Repeated opinions across videos must be merged before testing, because a big pile of overlapping claims inflates the multiple-testing count and hides how many ideas were really tested."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/merge.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/cluster.py]
tags: [trading]
---

One creator can say the same idea in many videos. Each video gives a new claim, but the idea is still one idea. Merge repeats before testing.

## Why merging comes first

- **A repeat is not a new try.** Each test raises the bar for every rule through the multiple-testing correction. See [[multiple-testing]] and [[judging-a-backtest]].
- **A big pile of claims hides the real count.** If one idea fills ten rows, the project looks like it tested ten ideas. It tested one.
- **Overlaps come from extraction.** One video can produce several overlapping candidate claims from one window. Merge same-source overlaps first, then merge repeats across videos. See [[claim-merging-keys]].

## Real counts from the project

The merge pass this week collapsed overlapping claims:

- **861** overlapping Chinese-text claims collapsed into **497**.
- **2,597** claims went down to **1,736**.

The merged claim keeps the strongest version, and a merged count records how many pieces became one. The quote stays in its original text. See [[keep-quotes-verbatim]].

## What does not merge

Claims merge only when their source, asset, timeframe, direction, rule action and policy state match. A case study or a position update stays in its own group; see [[not-a-rule]].

## Rule

1. Merge overlapping claims from one source before the cross-video step.
2. Merge repeats across videos before you count tests.
3. Report the merged count, not the raw claim count.
4. Keep blocked and policy rows out of the multiple-testing count. See [[blocked-for-missing-number]].

Links: [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md), [docs/scoring.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md), [src/claims/merge.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/merge.py), [src/claims/cluster.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/cluster.py).
