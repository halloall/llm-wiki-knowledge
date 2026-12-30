---
title: "One-field-short rules"
summary: "When a rule statement misses one field (entry, exit, stop, timeframe or asset), mark that field missing with a written reason instead of guessing."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/extractor.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/complete_rules.py, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md, https://github.com/halloall/youtube-trading-credibility/blob/main/config/asset_aliases.yaml]
tags: [trading]
---

Many rule statements name most of a rule but miss one field: entry, exit or stop, timeframe, or asset. The honest move is to **record which field is missing, with a written reason**, and not fill it with a guess. See [[testable-claim]] for the current testability rule, [[testable-rule]] for the fields a test needs and [[blocked-for-missing-number]] for the backtest block record. A missing period, threshold, stop or target may come only from the creator's own words, with the exact sentence stored; see [[reading-the-text-before-guessing]].

## The fields a rule needs

A backtest needs asset, timeframe, direction, entry, stop or invalidation, and target or exit. A rule statement that lacks one of these is not a result, and it is not a pass or a fail.

## What the extractor records

The rule extractor leaves an absent part as `None` and lists it in `testability_reason`: "Missing: ...". Nothing is guessed.

- **Video, Telegram or post claim:** testable needs entry, stop or invalidation, target or exit, and at least one of asset or timeframe. If a part is absent, the claim is `partly_testable` and the reason names the missing parts (entry condition, stop/invalidation, target/exit, timeframe or asset). If both asset and timeframe are absent, it is `not_testable`, with confidence capped at 0.20.
- **Written blog claim:** testable needs asset, timeframe, entry, and exit **or** stop. A blog rule can be testable with no separate stop, because prose often states entry and exit only. An absent field stays `partly_testable`, and the reason lists it.
- **Ambiguous asset:** a name that could be more than one ticker stays empty with a reason. The alias map says: no ticker is guessed.

## Check the wider text before you call a field missing

A rule sentence can sit next to the sentence that names the asset, timeframe or stop. The extractor reads the claim's own paragraph, or a centered window of about 1,500 characters total (about 750 on each side), whichever is smaller, and fills a missing part **only** when that text states it. See [[testable-claim]] for the strict window, the block window and `distance_chars`. When a field is filled, the claim records:

- `filled_from_context: true`
- `context_fill_range`: the start and end of the slice it read
- `context_fill_parts`: which parts came from outside the quote
- `field_sources[field]`: the exact quote, `window` and `distance_chars`

It never overwrites a part that the quote already has. Filling from context is not guessing: the words are in the source, and the claim says where they came from.

## When the field is truly absent

1. **Name the missing field in one line**, using words from the source. Example: "no RSI period, entry trigger, stop distance or timeframe."
2. **Keep the quote and its context.** Do not turn a commentary sentence into a rule. See [[keep-quotes-verbatim]].
3. **Mark the claim `partly_testable` or `not_testable`**, or mark the backtest spec `blocked` with the exact missing item and reason. Blocked rows stay out of trade counts, result tables, multiple-testing counts and bands.
4. **Use a default only when it is documented and marked.** A default interpretation needs an explicit `interpretation: default` and a `defaults` map with named constants, and `rule_source` becomes `mixed` or `inferred`. If no default is honest, keep the row blocked.
5. **Send low-confidence or partial claims to human review** (`review: needs_human`) instead of promoting them.

## Why record the gap

One guessed field can turn a vague sentence into a rule the creator never stated. The test then scores your guess as if it were the creator's claim. Recording the gap keeps the result honest and also shows a pattern in what creators leave out. See [[what-creators-leave-out]] for the counts and examples, and [[testing-a-trading-rule]] for the full method.

Links: [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md), [src/claims/extractor.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/extractor.py), [src/claims/complete_rules.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/complete_rules.py), [docs/backtest-status.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md), [docs/backtest-methods.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md), [config/asset_aliases.yaml](https://github.com/halloall/youtube-trading-credibility/blob/main/config/asset_aliases.yaml).
