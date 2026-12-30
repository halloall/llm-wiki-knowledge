---
title: "Claim merging keys"
summary: "Two claims count as one idea only when source, asset, timeframe, direction, rule action and policy state all match; merging across assets or directions hides real differences."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/merge.py, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md, https://github.com/halloall/youtube-trading-credibility/blob/main/schemas/claim.schema.json]
tags: [trading]
---

Two claims count as one idea only when all of these match:

- **Source:** channel, source type and source id.
- **Asset:** the sorted asset list, not one asset of a pair.
- **Timeframe:** for example 15m or daily.
- **Direction:** long, short or both.
- **Rule action:** entry long, entry short, entry both, exit, stop or target.
- **Policy state:** the written policy reason, or none. See [[not-a-rule]].

When every field matches, the claims merge. The strongest version is kept: first by testability, then confidence, field count and quote length. Its merged count records how many pieces became one. See [[counting-one-idea-once]].

## Why the key is strict

- **Across assets:** the same rule can win on one asset and lose on another. Costs, volatility and history differ. Merging BTC and TSLA would hide that.
- **Across directions:** a long rule and a short rule are not the same test. Merging them mixes opposite trades.
- **Across timeframes:** a 15m signal and a daily signal have different noise and costs.
- **Across sources:** the same idea in two videos is a repeat for cross-video clustering, not a same-source overlap. Keep the source in the key so the two steps do not blur.
- **Across policy states:** a case study or position update must not merge into a repeatable rule. See [[not-a-rule]].

## What the merge does not touch

The stored quote stays in its original words. The merged row keeps one strong quote and drops the weaker duplicate rows, but it does not rewrite the evidence. See [[keep-quotes-verbatim]] and [[testable-rule]].

## Rule

1. Use the full key. Do not merge on text similarity alone.
2. Keep a merged count so the raw claim count is still visible.
3. Re-check the key when a new field is added to the schema.
4. Link each merged cluster back to its source claims.

Links: [src/claims/merge.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/merge.py), [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md), [schemas/claim.schema.json](https://github.com/halloall/youtube-trading-credibility/blob/main/schemas/claim.schema.json).
