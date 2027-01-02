# Log

## 2027-01-02 maintain: Profitability guard on random-control percentiles

Added source [[raw/trading/chat-notes-profitability-guard.md|chat-notes-profitability-guard]]. Updated [[random-entry-control]] with the rule that caps the percentile at 0 when a rule loses money after costs, and the measured effect on the 201 done specs (18 losing specs were at or above the 90th percentile at 5 bp before the guard).

## 2027-01-02 maintain: Forward-scoring aliases and transcript quality flags

Added source [[raw/trading/chat-notes-forward-scoring-and-transcript-quality.md|chat-notes-forward-scoring-and-transcript-quality]]. Updated [[forward-bands]] with the asset alias map (ambiguous text stays empty, ticker never guessed), the per-horizon drop-reason counts and why long-horizon cells are often open. Updated [[transcript-sources]] with what happens to a flagged transcript (report only, skip empty, down-weight too_short and truncated by 0.2, the repetitive false positives, 6 of 637 flagged). Added to [[audit-your-own-numbers]] that a doc example was never a stored transcript.

## 2026-12-30 maintain: Cluster dedup and forward calls

Updated [[counting-one-idea-once]] with the 14-day cluster window, the blog-to-video merge rule, the current count (821 testable claims in 411 clusters) and why forward calls still count once per source; linked [[forward-bands]] and [[two-evidence-tracks]].
