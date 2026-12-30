---
title: "Not a rule: trade examples and position updates"
summary: "Trade case studies and personal position updates cannot be backtested as rules; keep them visible with a written reason instead of deleting them."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/policy.py, https://github.com/halloall/youtube-trading-credibility/blob/main/schemas/claim.schema.json, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md]
tags: [trading]
---

Some claims are not rules. Two common kinds are trade case studies and personal position updates. They cannot be backtested, and they should not be deleted.

## The two policy reasons

- **Trade case study:** a past trade, a real example or an anecdote. Examples: "case study", "my last trade", or words like 案例 and 复盘 in Chinese.
- **Own position:** the creator's own position, entry, stop, target or plan. Examples: "my position", "I bought", or 我的仓位 and 我买了 in Chinese.

## Why they are not rules

- **A past trade is not repeatable.** It happened once, with facts known after the fact. A program cannot repeat it without hindsight.
- **A personal plan is not a rule.** It is one person's position, not a condition that says when to enter or exit.
- **Testing them would invent a rule.** You would have to guess an entry, stop or target that the speaker never stated. See [[testable-rule]] and [[one-field-short-rules]].

## How to keep them visible

Do not delete the claim. Keep it with a written reason:

1. Set `policy_reason` to `trade_case_study` or `own_position`.
2. Force testability to `partly_testable`, with the policy text as the reason.
3. Set review to `needs_human`.
4. Never let it become `testable` or produce a spec.
5. Merge it only with claims that have the same policy state. See [[claim-merging-keys]].

Why keep them: the rows show what creators spend time on, they stay auditable, and later runs do not re-extract them as new rules. They also stay out of the multiple-testing count. See [[counting-one-idea-once]].

Links: [src/claims/policy.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/policy.py), [schemas/claim.schema.json](https://github.com/halloall/youtube-trading-credibility/blob/main/schemas/claim.schema.json), [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md).
