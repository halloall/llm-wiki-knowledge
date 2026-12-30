---
title: "Read the text before you guess"
summary: "A missing period, threshold, stop or target must come from the creator's own words, with the exact sentence stored; a rule with a guessed number is not a test."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/complete_rules.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/extractor.py, https://github.com/halloall/youtube-trading-credibility/blob/main/schemas/claim.schema.json]
tags: [trading]
---

When a rule sentence misses a period, threshold, stop or target, first **read the text around it**. Fill the field only when the creator states it in their own words. If the words are not there, the field stays missing. Never fill it with a guess. See [[one-field-short-rules]] and [[keep-quotes-verbatim]].

## Read the wider text first

A rule sentence can sit next to the sentence that names the stop, the period or the threshold. Before you call a field missing, check the stored transcript or post around the quote.

- The check window is wider than the stored quote, so the sentence that completes the rule is in view.
- The extractor fills a missing part only when that text states it. It never overwrites a part the quote already has.
- The claim records that the fill came from context, and where it read.
- This is not guessing. The words are in the source.

## Keep the exact sentence

Every filled field keeps the creator's sentence, word for word, with the claim. The claim marks the field as coming from a quote and stores that sentence in its own field. A reviewer can read the sentence and check the field against it.

- Store the original sentence in its original characters. Do not translate or tidy it.
- Store the sentence with the claim, not a summary of it.
- If the creator does not state the field, leave it empty. See [[blocked-for-missing-number]].
- The sentence is evidence. Without it, a reader cannot tell a fact from an inference.

## Still missing means still short

After the wider read, many rules stay short. Record which field is missing and a short written reason, such as "no explicit stop or period in the quote or checked context". Do not infer a stop, period, threshold, asset or timeframe just to finish the rule.

A documented default is the only exception. Mark it as a default, name the constant, and set the rule source to mixed or inferred. A default without that mark is a guess. See [[testable-rule]] and [[testing-a-trading-rule]].

## Why a guessed number is not a test

- **It tests your guess.** A backtest of a rule with a made-up period or stop scores the guess, not the creator's claim.
- **It hides the gap.** The row looks like a tested rule. No one sees that the creator never stated the number.
- **It makes the creator look better or worse by your choice.** A guessed stop can turn a losing rule into a winning one, or the reverse.
- **It blocks the honest answer.** The useful finding is that the rule cannot be tested as stated. See [[what-creators-leave-out]].

## Practical rules

1. Read the wider text around the quote before you mark a field missing.
2. Fill a field only from the creator's own words, and store the exact sentence.
3. Leave the field empty when the words are not there, with a written reason.
4. Use a default only when it is documented and marked as one.
5. Treat a rule with a guessed number as not tested.
6. Audit your own results too; see [[audit-your-own-numbers]].

Links: [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md), [src/claims/complete_rules.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/complete_rules.py), [src/claims/extractor.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/extractor.py), [schemas/claim.schema.json](https://github.com/halloall/youtube-trading-credibility/blob/main/schemas/claim.schema.json).
