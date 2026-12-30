---
title: "Stale derived data after a price rebuild"
summary: "A rebuilt price file left 160 of 160 Bitcoin forward returns stale while 1,189 other calls stayed correct; a SHA-256 and row count per price file makes this impossible to miss."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/forward-returns.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/audit.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/forward/scorer.py, https://github.com/halloall/youtube-trading-credibility/blob/main/scripts/data/check_freshness.py]
tags: [trading]
---

A derived file is any result built from another file. Forward returns are derived from daily price files. When a price file is rebuilt, a derived file keeps the old numbers until the pipeline runs again. See [[forward-bands]] and [[two-evidence-tracks]].

## What happened

The Bitcoin daily price file was rebuilt with new prices. Forward scoring did not run again. The stored forward results still held entry and exit prices from the old file.

- **160 of 160** Bitcoin forward returns at 1 week were stale.
- **1,189 other calls** stayed correct.
- After the rescore, **195 of 1,398 calls** changed.
- The largest change was **51.10 bp at 1 week**.
- **0 channel bands changed.**

The last line matters. The error did not move any band, but the stored numbers were still wrong. A quiet outcome is luck, not a clean pipeline.

## Why it is easy to miss

- **Dates and status still look right.** Entry and exit dates, ticker, direction and hit flags were correct. Only the prices were old.
- **Only one asset broke.** Every other asset matched, so a general check on a few calls can pass.
- **The result files look valid.** The numbers were real numbers from a real earlier run. No error was raised.

## The guard: a fingerprint per price file

Store a fingerprint for every price file a result reads, for the asset and for the benchmark. Each entry holds the path, the file name, the row count and a SHA-256 hash. Put it in the forward summary file next to the results.

- **Before scoring:** compare each stored fingerprint with the current file. If a file changed, is missing, is new, or has no stored fingerprint, mark it stale and rescore every call.
- **In the freshness check:** fail loudly and list each stale series. A partial or bad run then fails the workflow instead of publishing old numbers.
- **In the workflow:** run the check after scoring, so a mismatch stops the job.

Use the hash and the row count, not the file modification time. A git checkout changes file times without changing the data. See [[reusing-public-data]] for file handling.

## Why this beats a reminder

A written rule such as "rescore after a price rebuild" depends on someone remembering. A stored hash turns the rule into a check that fails by itself. The same idea applies to any file derived from price data, such as backtest runs and scorecards. A checker that reads stored inputs directly also finds this class of bug; see [[audit-your-own-numbers]].

## Practical rules

1. Find every output that reads a price file.
2. Store path, row count and SHA-256 for each price file it used, including benchmarks.
3. Compare before and after every scoring run, and fail on any mismatch.
4. Rescore and rebuild all downstream files after a price rebuild.
5. Check that the outcome did not change, but never use "the bands did not move" as proof that the data was fresh.

Links: [docs/forward-returns.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/forward-returns.md), [docs/audit.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/audit.md), [src/forward/scorer.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/forward/scorer.py), [scripts/data/check_freshness.py](https://github.com/halloall/youtube-trading-credibility/blob/main/scripts/data/check_freshness.py).
