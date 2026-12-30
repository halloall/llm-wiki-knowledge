---
title: "Two evidence tracks: the rule test and the forward call"
summary: "Backtest bands score executable rules; forward bands score dated calls, and the two verdicts can disagree."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/forward-returns.md, https://github.com/halloall/youtube-trading-credibility/blob/main/data/forward/summary.json, https://github.com/halloall/youtube-trading-credibility/blob/main/data/scorecards/forward_bands.md]
tags: [trading]
---

The project keeps two separate track records for each creator. They answer different questions and are never merged into one score.

## Track 1: the rule test (backtest)

A backtest takes one complete rule and runs it on stored history with costs. Its result feeds the red, black or gray backtest band through the scoring rules in [[channel-scoring]] and [[judging-a-backtest]]. See [[red-black-grey-labels]] for the current channels in each band. Latest totals: **59 tested claims**, **40,393 trades**, **68 done specs** (5 no signal, 65 blocked).

## Track 2: the forward call

The band method is on [[forward-bands]]. Forward scoring judges what the creator said after the call:

- Input: a claim with direction `long` or `short`, at least one stored daily asset, and a source date. The date comes from the claim, the video upload date, or the blog/Telegram post date. On 2026-12-29 there were **590 claim dates and 667 video dates**, 0 post, 0 missing.
- Entry: the **open** of the first stored daily bar strictly after the call date. A call on a 2023 video is measured in 2023, not today.
- Horizons: **5 trading days (1 week), 21 (1 month), 63 (1 quarter) and 252 (1 year)**. Exit at the close of the 5th, 21st, 63rd or 252nd trading bar after the call date.
- Benchmark: **SPY** for stocks, ETFs and FX; **BTC-USD** for crypto. A BTC-USD call uses BTC-USD as both asset and benchmark, so its excess return is 0 by definition.
- Return: `raw_return = exit_close / entry_open - 1`; `excess_return = raw_return - benchmark_return`. A short call is right when its raw return is below 0 (the sign flips).
- **No fees or slippage** are applied. These are raw price moves, not a tradable net return.

Latest counts: 8,140 claims total; 2,997 directional; 1,181 directional claims with a stored asset (1,816 without, 182 of them ambiguous). That gives 1,257 eligible calls after dedup, scored at 1w 1,216, 1m 1,125, 1q 851 and 1y 162.

## Deduplicating repeat calls

Forward scoring keeps one call per idea per source video or post. The key is channel, source type, source id, asset, direction and normalised entry/exit/stop/target/risk rule text. The first call (by date, then claim id) is kept and carries `repeat_count`, the number of repeats merged. The same idea in a different video or post stays a separate call.

Latest dedup: **1,379 calls before dedup, 122 removed, 1,257 remaining**. Backtesting uses a separate cross-video cluster rule with a 14-day window; see `docs/scoring.md` and [[testing-a-trading-rule]].

## The 30-call trust line

Each channel gets a forward band **per horizon**, with fixed thresholds in `src/scoring/forward_bands.py`:

- Fewer than **30 scored calls** at that horizon: **gray** (too little data).
- Otherwise **red** when mean excess return is above 0 and hit rate is at least **50%**.
- Otherwise **black**.

30 scored calls is a low bar, not proof of skill. With 30 calls the standard error of a hit rate near 50% is about **9 percentage points**, so many channels can cross the line by chance. Every row shows its `n`, and rows under 30 calls are marked too small to trust.

## Why a black backtest and a red forward call can both be true

They measure different things. A backtest judges **our executable reading of one complete rule** on history, with costs and a stop. A forward call judges **the direction the creator named on a dated video or post**, as a raw price move against a benchmark, without costs. A creator can make correct market calls and still publish rules whose exact executable version loses, or the other way round.

Real examples from the 2026-12-29 scorecards:

| Channel | Backtest band | Forward band |
| --- | --- | --- |
| PyQuant News | black, score 31.23 (7 tested claims, 3,528 trades) | red at 1w, 1m and 1q (85 calls each: 58.8%, 60.0%, 52.9% hit; excess +0.27%, +2.25%, +3.60%); gray at 1y (20 calls) |
| Quantified Strategies | black, score 18.91 (23 tested claims, 6,900 trades) | red at 1w (270 calls, 54.4% hit, excess +0.14%); black at 1m, 1q and 1y |
| The Rumers | black, score 14.53 (3 tested claims, 870 trades) | red at 1q (94 calls, 55.3%, +3.95%) and 1y (49 calls, 53.1%, +43.83%); black at 1w and 1m |

The opposite also happens: The Algorithmic Advantage is gray on the backtest (score 58.13, 1 tested claim, 196 trades) and red at 1w (37 calls, 56.8% hit, +0.48%) but black at 1m (37 calls, 35.1% hit, -0.85%).

## How the list handles it

Forward bands are **separate evidence** from backtest bands. They never change a backtest band, and the two numbers are never merged into one score. Each track needs its own audit and freshness check; see [[audit-your-own-numbers]] and [[stale-derived-data]]. The site shows the forward band beside the backtest band, per horizon. A red forward band on a black or gray backtest channel is **not** a recommendation; the red list stays the good list and the black list stays the not-recommended list. A forward-red channel is treated as credible for test priority (it gets its complete clusters tested), but its backtest band only moves when backtest results change.

Links: [docs/scoring.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md), [docs/forward-returns.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/forward-returns.md), [data/forward/summary.json](https://github.com/halloall/youtube-trading-credibility/blob/main/data/forward/summary.json), [data/scorecards/forward_bands.md](https://github.com/halloall/youtube-trading-credibility/blob/main/data/scorecards/forward_bands.md), [src/scoring/forward_bands.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/scoring/forward_bands.py), [src/forward/scorer.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/forward/scorer.py).
