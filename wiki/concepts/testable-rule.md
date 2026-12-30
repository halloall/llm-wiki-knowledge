---
title: "Testable rule"
summary: "A rule needs entry, stop or invalidation, target or exit, and asset plus timeframe to be testable."
sources: [trading/buffy-notes.md, trading/backtest-methods.md, trading/backtest-summary.md]
tags: [trading]
---

A rule needs all four parts to be testable. See [[testable-claim]] for the current extractor rule, counts and worked examples:

1. Entry.
2. Stop or invalidation.
3. Target or exit.
4. Asset plus timeframe.

Without them it is an opinion, not a strategy. A trade case study or a personal position update is not a rule either; see [[not-a-rule]]. The extractor also allows a written blog rule with entry and exit or stop, plus asset and timeframe, and does not require direction; see [[testable-claim]].

The backtest spec marks each rule block with a one-line `basis` that names the transcript sentence or the plain reading chosen. `rule_source` is `quoted`, `inferred` or `mixed`. Mixed and inferred rules are our reading of the creator's words, so the result judges our reading as much as the creator's claim.

Of 15 shortlist claims, 7 were tested and 8 were blocked. Five blocked claims had `blocker: rule` because the rule detail was missing. For example, a transcript that names BOS, CHoCH and order blocks but does not define swing pivots, confirmation or order-block detection cannot be fixed without guessing. Other blocked examples use discretionary zones or a custom indicator described only in words.

Blocked rows are not results. A claim is `status: ready` only when every needed rule has a basis. When only one field is missing from a rule statement, record it with a written reason; see [[one-field-short-rules]]. The quote that supports each field stays in its original characters; see [[keep-quotes-verbatim]].

Examples of testable pages: [[btc-daily-outside-bar]], [[macd-triple-divergence]] and [[btc-1h-ema-adx-stoch-rsi]]. See [[testing-a-trading-rule]] for the full method and the six parts (asset, timeframe, entry, exit, stop and direction). See [[backtest-summary]] and [[backtest-methods]].
