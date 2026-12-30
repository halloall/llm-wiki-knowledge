---
title: "When a rule is blocked for a missing number"
summary: "When a creator never states a threshold, period, stop or asset, mark the rule blocked with the exact missing item instead of guessing."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md]
tags: [trading]
---

A rule cannot be tested when a number or setting it needs is not in the source. The honest move is to mark the spec **blocked** and name the exact missing item. Do not fill the gap with a guessed period, threshold, stop or asset. A blocked row is not a result, and it is not a pass or a fail. See [[testable-claim]] for the current rule, [[one-field-short-rules]] for the case where a rule statement misses one field, and [[reading-the-text-before-guessing]] for the rule that a missing number must come from the creator's own words.

## What counts as missing

A test needs a program to decide every trade. That needs asset, timeframe, direction, entry, exit, stop and target. See [[testable-rule]]. Typical blocks:

- a missing indicator period or threshold (SMA, Bollinger, ADX or RSI settings);
- a missing stop or stop distance;
- a missing asset or timeframe;
- a missing direction;
- an entry that is not executable (only a description of market behavior, or a placeholder such as "high X days ago").

The counts and the blocked-spec examples are on [[what-creators-leave-out]].

## How to record a block

1. Write the missing item in one line, with words from the source. Example: "no RSI period, entry trigger, stop distance or timeframe."
2. Keep the quote and its context. Do not turn a commentary sentence into a rule. See [[testing-a-trading-rule]] and [[keep-quotes-verbatim]].
3. If an engine block is the only gap, build the block and run the spec; do not mark the creator's rule missing. See [[engine-blocks]].
4. If a default is allowed and documented, mark it as a default and set `rule_source` to `mixed` or `inferred`. If no default is honest, keep the spec blocked.
5. Leave blocked specs out of trade counts, result tables, multiple-testing counts and bands. See [[judging-a-backtest]].

## Why record it

Many creators describe entries but leave out exits. Recording the gap is useful information about the creator and keeps the test honest. A full list of blocks shows which rules cannot be tested as stated, and why, without turning a guess into a result. The same principle applies to missing captions: inspect before you mark a row failed; see [[transcript-sources]].
