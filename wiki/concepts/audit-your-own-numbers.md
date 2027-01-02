---
title: "Audit your own numbers"
summary: "An independent auditor that does not import the backtest engine reproduced 80 of 80 published values and all 6,418 trade rows, and still found stale forward data."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/audit.md, https://github.com/halloall/youtube-trading-credibility/blob/main/scripts/audit/replay.py, https://github.com/halloall/youtube-trading-credibility/blob/main/scripts/audit/audit_backtests.py, https://github.com/halloall/youtube-trading-credibility/blob/main/scripts/audit/audit_forward.py, chat-notes-forward-scoring-and-transcript-quality.md]
tags: [trading]
---

An independent auditor checks published results with its own code. It must **not import the backtest engine**. It reads the same stored specs and price files and builds the trades again from the start. See [[judging-a-backtest]] for the checks that judge the result itself.

## What the auditor did

- It wrote a separate YAML and Parquet loader, signaller, filler, sizing and cost simulator, in its own folder. It imports no part of `src.backtest`.
- It ran each audited spec at both stored cost levels, from the stored price files and the stored manifest rules.
- It compared its values with the stored result files, the summary file and the scorecard rows.
- It also checked forward calls against the stored daily price files: call date, asset, direction, entry, exit and return.

## What it reproduced

- **80 of 80 published values** matched: trades, win rate, profit factor and total return, at both cost levels.
- **All 6,418 trade rows** matched field by field: side, bars, timestamps, prices, stop, exit reason, size, fees, risk and profit.

The matched column is strong evidence that the engine does what the specs say, across daily and intraday specs and several exit, stop and entry styles.

## What it still caught

The auditor also checked the forward calls. Most matched, but **every Bitcoin forward return was stale** after the Bitcoin price file was rebuilt. See [[stale-derived-data]] for the numbers and the fix.

It also marked the limit of its own check: it recomputed the scorecard scores from the stored drawdown, random-entry and out-of-sample parts. It did not recompute those parts from raw data. A passing audit covers what it re-derived, nothing more.

## Check your own examples too

The audit also covers the examples written in the docs. One video the docs quoted as a sample, `946sFU0XHCc`, was not in the stored transcripts at all: captions are off and its text came from a one-off API test. The docs line was corrected so nobody trusts a number that was never stored. When a doc quotes a number, check the stored file behind it. See [[transcript-sources]].

## Why separate code beats re-running the engine

- **Re-running the same code gives the same bug.** A second run of the engine only shows the run is repeatable. A wrong cost rule, a wrong bar alignment or a wrong stop order passes both runs.
- **Separate code fails in different places.** A second implementation makes its own choices for loading, order of checks and cost rounding. If the two agree on every value, the chance that both share the same mistake is much lower.
- **It checks the whole chain.** The auditor tests that stored specs and stored prices produce the stored numbers. Re-running the engine tests only the last step.
- **It finds wrong inputs too.** An engine audit would not notice that a derived file still holds old prices. An auditor that reads price files directly does.

## Limits

An independent auditor shares the same inputs. If a stored price file or spec is wrong, both the engine and the auditor read the wrong input and agree. Check the price data first; see [[check-price-data]]. A clean audit is a check on the code and the stored numbers, not proof that the data is right.

## Practical rules

1. Keep the auditor in its own folder and import nothing from the engine.
2. Feed it only the stored specs, price files and manifest rules.
3. Compare exact values, not rounded ones, and record the largest difference.
4. Copy the engine conventions from the written method, not from the engine code. See [[testing-a-trading-rule]].
5. Audit every track, not only the backtests. The bug found here was in the forward track. See [[two-evidence-tracks]].
6. Write down what the audit did not check.

Links: [docs/audit.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/audit.md), [scripts/audit/replay.py](https://github.com/halloall/youtube-trading-credibility/blob/main/scripts/audit/replay.py), [scripts/audit/audit_backtests.py](https://github.com/halloall/youtube-trading-credibility/blob/main/scripts/audit/audit_backtests.py), [scripts/audit/audit_forward.py](https://github.com/halloall/youtube-trading-credibility/blob/main/scripts/audit/audit_forward.py).
