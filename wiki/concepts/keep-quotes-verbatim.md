---
title: "Keep quotes verbatim"
summary: "Store the original sentence in its original characters as the evidence, and normalise only a separate copy for matching, dedup and ids."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/extractor.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/cluster.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/matching.py, https://github.com/halloall/youtube-trading-credibility/blob/main/schemas/claim.schema.json]
tags: [tools]
---

A claim extractor stores the sentence that carries the rule in the source's **original characters**, untouched. It normalises a **copy** only when it needs to compare text, deduplicate or build an id. See [[chinese-trading-text]] for the text traits this protects against, and [[testable-claim]] for which fields the stored quote must support.

When a missing field is filled from the wider text, the exact sentence stays with the claim; see [[reading-the-text-before-guessing]].

## Why the stored quote stays verbatim

- **It is the evidence.** Every field (`assets`, `timeframe`, `entry_rule`, `stop_rule`, and so on) is read from that window. A reviewer must be able to check the field against the transcript sentence.
- **Translation and correction hide mistakes.** If the quote is translated or "fixed", a wrong reading looks true and no one can see it. An ASR homophone or a missing number must stay visible.
- **It keeps the claim honest.** A claim must say what the speaker said, not what a later editor thinks they meant. See [[testing-a-trading-rule]].

## How the project does it

- `quoted_text` is the exact rule sentence plus **two sentences before and after** (three for written blog posts), not a summary. It is capped at about **400 characters**; context is trimmed from the far ends at sentence breaks and the rule sentence is kept whole.
- Long unpunctuated Chinese is cut at commas or into character chunks so the window has context. The cut rule is recorded in the claim docs.
- Storage keeps the full quote in the claim JSON file. The light `index.jsonl` row drops only `quoted_text` to stay small; the quote is not shortened.
- To find where the quote sits in the source, the code first searches for the exact string, then falls back to a normalised character stream only to get the position. The fallback never changes the stored quote.

## Normalise a copy, never the original

Comparison needs a stable form, so a separate copy is normalised:

- **Claim id and dedup:** NFKC, lowercase, punctuation and whitespace removed, then hashed with the channel key. The same text gives the same `claim_id`.
- **Clustering:** the same normalisation runs on a copy of the rule text to compare ideas. Clusters pick the longest original quote as the representative.
- **Blog-to-video matching:** NFKC, lowercase, stopwords removed for English and CJK bigrams for Chinese; titles drop channel suffix, date suffix and hashtags.
- **Rule fields:** `rules_normalised` stores structured values (asset, timeframe, direction, entry blocks, stop, target) next to the original rule sentences. It is a parsed view, not a replacement for the quote.

## Practical rules

1. Store the original sentence in the original characters and script. Do not translate it.
2. Keep context sentences before and after, so a reviewer sees the meaning around a short rule.
3. Normalise only a copy, and only for matching, dedup or ids.
4. Do not fix ASR homophones or join split letters in the stored quote. Record uncertainty in another field.
5. If a long sentence must be split, record the split rule and keep the rule sentence whole.
6. When you show a quote to a person, show the stored original, not the normalised copy.

Links: [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md), [src/claims/extractor.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/extractor.py), [src/claims/cluster.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/cluster.py), [src/claims/matching.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/matching.py), [schemas/claim.schema.json](https://github.com/halloall/youtube-trading-credibility/blob/main/schemas/claim.schema.json).
