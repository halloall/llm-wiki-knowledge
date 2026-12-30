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

## Clusters across videos

For backtests the project adds a second level of dedup (`src/claims/cluster.py`). Claims from the same channel with the same idea collapse into one cluster when they sit inside a rolling **14-day** window. The idea key is channel, asset, side, normalised rule text, and the same stop and exit values.

- Each cluster stores `latest_date`, `repeat_count`, `source_videos` and `source_video_count`.
- A cluster that already has a spec adds no new spec and no new backtest. The channel page shows the idea's source count, for example "1 rule, said in 4 videos".
- The window is 14 days because a creator often publishes several videos on one view in a short burst. The same idea 30 days later is a new cluster.
- Claims with no stored date stay in the same cluster, because no date is guessed.
- A blog post and its matched video can join one cluster even when the keyword key differs, if asset, timeframe and direction match and the rule text overlap is at least 0.35. If their dates are more than 14 days apart, they stay separate. The fuller text leads as the cluster representative.

Current count (2026-12-30): **821 testable claims in 411 clusters**.

## Forward calls count every time

Cluster dedup is for backtests only. Forward scoring (`src/forward/scorer.py`) keeps one call per idea per video or post, so the 1w to 1y record stays as said. See [[forward-bands]] and [[two-evidence-tracks]]. Clusters decide which ideas get tested. Forward scoring measures what was said, and when.

## Rule

1. Merge overlapping claims from one source before the cross-video step.
2. Merge repeats across videos before you count tests.
3. Report the merged count, not the raw claim count.
4. Keep blocked and policy rows out of the multiple-testing count. See [[blocked-for-missing-number]].

Links: [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md), [docs/scoring.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md), [src/claims/merge.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/merge.py), [src/claims/cluster.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/cluster.py).
