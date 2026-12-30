---
title: "Testing a trading rule from a video or blog"
summary: "How to turn a spoken or written rule into an executable spec, and why most published rules cannot be tested as stated."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/strategies/macd-triple-divergence.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md]
tags: [trading]
---

A rule is testable only when a program can decide every trade with no discretion. That needs six parts: **asset, timeframe, entry, exit, stop and direction**. The extractor's rule parts are asset, timeframe, direction, entry, exit, stop and target (7 parts). See [[testable-rule]] for the short version.

## From words to an executable spec

1. Keep the exact source sentence and its context. The claim quote is the rule sentence plus two sentences before and after for a video (three for a blog post), capped at about 400 characters. The quote is source text, not a summary.
2. Fill the fields: asset (mapped to a stored ticker or ETF proxy), timeframe, direction, entry rule, exit rule, stop rule, target rule and risk rule.
3. Resolve every number and setting. For indicator rules, the rule card also needs data venue, bar alignment, indicator parameters, sizing, costs and robustness variants. The [[buffy-notes]] source `macd-triple-divergence` card is a full example. Check the price data before any backtest and record which data version the result used; see [[check-price-data]] and [[reusing-public-data]].
4. Mark the source of each block with a one-line `basis` and set `rule_source` to `quoted`, `inferred` or `mixed`. Mixed and inferred rules judge our reading as much as the creator's claim.
5. If a detail is open, either use a documented default (`interpretation: default` plus a `defaults:` map) or mark the spec `blocked`. Never fill a number silently.

The extractor's testability rules in `docs/claims.md`:

- Asset and timeframe and entry and at least one of exit/stop/target: `testable`.
- Missing asset or timeframe: `partly_testable`.
- No asset and no timeframe: `not_testable`.
- For blog posts, a rule is `testable` with asset, timeframe, entry and exit **or** stop. A stated exit is enough; a stop is not required if the post says there is no stop-loss.

## Why most published rules cannot be tested as stated

Real counts from the public repo (2026-12-29):

- 8,140 claims were extracted from stored videos and posts. 2,997 are directional. Of those, 1,816 have no stored asset (182 were ambiguous) and 1,181 have a stored asset.
- Forward scoring keeps 1,257 calls after dedup (1,379 before; 122 repeats removed).
- Backtesting starts from 642 testable claims. Cross-video dedup groups them into 303 clusters: 298 eligible, 131 already covered by a spec, 3 held back, 5 incomplete and 164 waiting.
- 138 specs exist: **68 done, 5 no signal, 65 blocked**. Blocked totals: **59 rule, 3 indicator, 3 both, 0 data-only**. Blocked rows are not results.
- In the scan-config run described in `docs/claims.md`, 4,661 stored claims were 70 `testable`, 1,010 `partly_testable` and 3,581 `not_testable`.

The main blockers are missing parameters or no executable action; see [[what-creators-leave-out]] for the counts and a checklist, and [[blocked-for-missing-number]] for how to record a block. See [[backtest-methods]] and [[backtest-summary]] for the method and results, and [[engine-blocks]] for the blocks built to unblock real rules. Fee and failure lessons are on [[fee-sensitivity]] and [[why-spoken-rules-fail]].

Links: [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md), [docs/backtest-methods.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md), [docs/backtest-status.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md).
