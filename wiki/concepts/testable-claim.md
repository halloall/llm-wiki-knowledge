---
title: "Testable claim"
summary: "The current rule for when a trading claim counts as testable, partly testable or not testable, with the field names, window rules and counts."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/extractor.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/block_window.py, https://github.com/halloall/youtube-trading-credibility/blob/main/schemas/claim.schema.json, https://github.com/halloall/youtube-trading-credibility/blob/main/data/claims/index.jsonl]
tags: [trading]
---

A **testable claim** is a statement that a program can turn into trades with no guessed field. The rule below is the current one in the `youtube-trading-credibility` repo. Check a claim against it before you write a spec or call it a result. See [[testable-rule]] for the rule fields and [[one-field-short-rules]] for recording a missing field.

## What a claim needs, in order

The extractor has three labels in the field `testability`: `testable`, `partly_testable` and `not_testable`. It writes the reason in `testability_reason`. The rule comes from `src/claims/extractor.py` and is written out in `docs/claims.md`.

1. **Video, Telegram or post claim** (`source_type` is `video`, `telegram` or `post`):
   - `testable`: it has `entry_rule`, `stop_rule`, `target_rule` or `exit_rule`, and at least one of `assets` or `timeframe`.
   - `partly_testable`: it has an asset or a timeframe, but one or more of entry, stop, target or exit is missing. The missing parts are listed in `testability_reason` as "Missing: ...".
   - `not_testable`: it names no asset and no timeframe. The rule cannot map to market data. `confidence` is capped at 0.20.
2. **Written post claim** (`source_type` is `blog`):
   - `testable`: it has `assets`, `timeframe`, `entry_rule`, and `exit_rule` or `stop_rule`. A written rule can be testable with no separate stop, because prose often states entry and exit only.
   - `not_testable`: it reports backtest performance only and states no executable rule. The check looks for wording like "recorded N trades" or "profit factor" with no actionable entry. It is also `not_testable` when it names no asset and no timeframe (`confidence` capped at 0.20).
   - `partly_testable`: anything else. The missing parts are listed in `testability_reason`.
3. **Policy claims:** a trade case study or a personal position update is set to `partly_testable` with a written `policy_reason`. It cannot become `testable` or produce a spec. See [[not-a-rule]].

**Direction is stored in `direction` but is not required for testability.** No claim is blocked on direction alone (`docs/claims.md`). Entry, stop or invalidation, target or exit, asset and timeframe are the parts the extractor checks. The README-style wording "instrument, direction, entry, exit or target, and timeframe" is close, but the repo does not require direction.

A `testable` claim is still not a full backtest spec. It has enough fields for the spec-writing step. A `partly_testable` claim goes to human review first. See [[judging-a-backtest]] and [[testing-a-trading-rule]].

## Field names

The claim record matches `schemas/claim.schema.json`. The fields that decide or explain testability are:

- `testability`: `testable`, `partly_testable` or `not_testable`.
- `testability_reason`: short reason, with "Missing: ..." for partial claims.
- `assets`, `timeframe`, `direction`: the instrument, bar size and side found in the window.
- `entry_rule`, `stop_rule`, `target_rule`, `exit_rule`: the rule sentences that supply each part.
- `missing_field`, `short_reason`: for a credible-channel claim that stays one field short.
- `field_source`, `field_source_sentence`: where a filled field came from, and the exact creator sentence.
- `field_sources[field]`: per-field quote, `window` and `distance_chars` for a context fill.
- `context_fill_details[part]`: `{field, quote, window, distance_chars}` for each filled part.
- `field_window`: `strict` or `block` for written claims.
- `policy_reason`: `trade_case_study` or `own_position` for a policy claim.

## Window rules

A rule sentence can sit next to the sentence that names the stop, the asset or the timeframe. The extractor may fill a missing field from that wider text, but only when the text states it. It never overwrites a field the quote already has. See [[reading-the-text-before-guessing]] and [[keep-quotes-verbatim]].

### Strict window

Written claims carry `field_window: "strict"`. The quote itself is the rule sentence plus two sentences before and after (three for a blog post), capped at about 400 characters (`MAX_QUOTE_CHARS = 400` in `src/claims/extractor.py`).

For a missing field, the strict lookup reads the claim's own paragraph, or a centered window of about **1,500 characters** total (about 750 on each side of the claim sentence), whichever is smaller. A wider paragraph window is labelled `bounded_1500`; the paragraph window is labelled `paragraph`. The constant is `CONTEXT_WINDOW_CHARS = 1500` in `src/claims/extractor.py`, and the rules are in `docs/claims.md`.

The lookup never crosses a post boundary. It tries the nearest sentence first and prefers the paragraph. Questions, advice, warnings, examples, another trade, a different ticker, the opposite direction and conflicting repeated values stay rejected or missing. No value is inferred or guessed.

### Block window

The block window is a separate, optional pass for written posts: `src/claims/block_window.py`, `BLOCK_WINDOW_CHARS = 3000`, window label `block_3000`. It scans with the same strict rule and field analysis, then fills missing fields only from context sentences inside the same trade idea block, up to **3,000 characters** total, centered and clipped to the post. Section headings and other-trade markers end the block.

Its hard rules are stricter than the strict window:

- entry, exit **and** stop must all be exact quotes from the block, each strictly normalised;
- a target alone is not an exit;
- the asset must be named in the claim or its block, so an asset from the post header or title is rejected;
- the lookup never crosses another trade block, post or section heading.

Block claims get `field_window: "block"`, use a distinct `block` claim ID prefix, and cannot overwrite strict rows (`docs/claims.md`).

### `distance_chars`

`distance_chars` is the gap in characters between the claim sentence and the sentence that supplied the field: the end of the claim sentence to the start of the quote sentence, or 0 when the same sentence supplies it. The extractor writes it in `field_sources[field]` and `context_fill_details[part]`, next to `window`. It is defined in `src/claims/extractor.py` and `src/claims/block_window.py`; the schema description is in `schemas/claim.schema.json`.

## The numbers now

The current claim store, `data/claims/index.jsonl`, has **13,625 claims**:

| Testability | Claims |
| --- | ---: |
| `testable` | 821 |
| `partly_testable` | 5,639 |
| `not_testable` | 7,165 |

Of these, **6,477 are written-post claims** with `field_window: "strict"` (6,458 `blog` + 19 `telegram`). They split as **202 testable, 2,260 partly testable and 4,015 not testable**. "Written-post" here means claims extracted from written posts, not the number of posts. See [[one-field-short-rules]] for what a written claim needs.

`docs/claims.md` gives the earlier totals from the written-post pass before the daily extract: **13,603 claims = 821 testable / 5,620 partly / 7,162 not**, and **6,472 written-post claims = 202 testable / 2,258 partly / 4,012 not**. The testable totals are the same in both.

### Written extraction is saturated under the strict rules

- The block-window pass scanned **3,001** non-empty stored written posts. It produced **0 block rows**, **0 new testable claims** and **0 partly testable claims**. Fewer than 10 block-window claims were genuinely testable, so no specs, backtests or scorecards changed.
- An audit of the **22** old written-post testable claims found **0 genuinely pass** the current strict checks. They were false positives: fields from another trade, missing fields, analyst targets and ambiguous timeframes. Fewer than three passed, so the window was not widened again.
- The written-post testable count stays at **202**, and the selected 124 new posts hold **1** testable claim (Telegram Trade with Pat `c1b5c8050ffccf71`).

Widening the lookup window on written posts does not add a testable claim. The strict extractor is saturated there: most written claims stay partly testable or not testable because the missing part is truly not in the post. See [[what-creators-leave-out]].

## Worked examples

Each quote is copied verbatim from the stored claim JSON, from this repo at `halloall/youtube-trading-credibility`.

1. **Testable** (`data/claims/trade-with-pat/c1b5c8050ffccf71.json`, `source_type: telegram`):
   > EUR/AUD | Potential Upward Movement Buy Limit Order @ 1.65160 Target Profit @ 1.65707 Stop Loss @ 1.64611 Trade Safely
   
   Passes: it names the asset `EURAUD`, an entry (`Buy Limit Order @ 1.65160`), a target or exit (`Target Profit @ 1.65707`) and a stop (`Stop Loss @ 1.64611`). An asset or timeframe is enough; no separate timeframe is needed.

2. **Partly testable** (`data/claims/quantified-strategies/030b4bbd558caa7a.json`, `source_type: blog`):
   > A trader watching the same breach could test a continuation trade instead. The outcome depends on what price does after the move. 6. Pullback trading A pullback is a temporary move against a broader trend. Pullback traders look for a chance to enter the direction of the broader move after that pause or setback. The hard part is telling a short dip from the start of a reversal.
   
   Fails the full test: it has `assets` SPY and ES, `timeframe` daily and an entry, but no exit or stop. `missing_field` is `exit or stop`.

3. **Not testable** (`data/claims/quantified-strategies/3d3e1f94c289887d.json`, `source_type: blog`):
   > The last group includes currency pairs, gold and volatility signals. Fast RSI and stock pullbacks 1. Two-period RSI pullback with a previous-high exit The SPY setup buys short-term weakness and looks for a recovery above a previous high. The backtest from 1993 to 2023 recorded 470 trades averaging 0.57%, with 75% winners and a 23% maximum drawdown.
   
   Fails: it reports backtest performance only ("recorded 470 trades") and gives no executable entry, exit or stop rule. `testability_reason` is "Reports backtest performance only; it states no executable rule."

## Practical rules

1. Check the fields in order: entry, stop or invalidation, target or exit, asset and timeframe. Do not mark a claim testable just because it has a direction.
2. Label a claim `partly_testable` when a field is missing, and list the missing field.
3. Label it `not_testable` when it names no asset and no timeframe, or when it only reports performance.
4. Fill a missing field only from the creator's words in the allowed window. Record `window` and `distance_chars`.
5. Do not widen the window to raise the testable count. The written-post result shows that does not work.
6. Check a blocked or partial rule against [[blocked-for-missing-number]] before you build a spec.

Links: [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md), [src/claims/extractor.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/extractor.py), [src/claims/block_window.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/block_window.py), [schemas/claim.schema.json](https://github.com/halloall/youtube-trading-credibility/blob/main/schemas/claim.schema.json), [data/claims/index.jsonl](https://github.com/halloall/youtube-trading-credibility/blob/main/data/claims/index.jsonl).
