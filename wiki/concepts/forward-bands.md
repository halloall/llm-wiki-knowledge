---
title: "Forward bands: a separate track record"
summary: "Score a creator's dated calls by forward return against a benchmark, with a minimum call count before trusting the band."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/forward-returns.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/scoring/forward_bands.py, https://github.com/halloall/youtube-trading-credibility/blob/main/data/forward/summary.json]
tags: [trading]
---

A forward band is a track record built from what a creator said on a dated video or post. It measures the direction of the call after the call date, not whether an executable rule makes money. Keep it separate from the backtest track; see [[two-evidence-tracks]]. Forward returns are derived from daily price files, so a price rebuild needs a rescore and a freshness check; see [[stale-derived-data]].

## Method

1. Take each call with a direction (long or short), a stored daily asset and a source date.
2. Enter at the open of the first stored daily bar after the call date, so a call from 2023 is measured in 2023.
3. Measure forward return at four horizons: **1 week (5 trading days), 1 month (21), 1 quarter (63) and 1 year (252)**.
4. Compare with a benchmark: SPY for stocks, ETFs and FX; BTC-USD for crypto. Excess return is raw return minus benchmark return. A short call is right when its raw return is below zero.
5. Apply no fees or slippage at this stage. Forward returns are raw price moves, not net tradable returns.

## The minimum call count

Build a band per horizon. With fewer than **30 scored calls**, the band is gray because there is too little data. With 30 or more calls, the band is red when mean excess return is above zero and the hit rate is at least 50%; otherwise it is black. The 30-call line is a low bar: with 30 calls the standard error of a hit rate near 50% is about 9 percentage points. Always show the call count. These forward bands are separate from the channel labels on [[red-black-grey-labels]].

## Why it is a separate track

A backtest judges the executable reading of one complete rule on history, with costs and a stop. A forward band judges the direction the creator named on a dated call, as a raw price move against a benchmark, without costs. They answer different questions and can disagree: a correct call can sit beside a rule whose exact version loses, and the reverse. Do not merge the two into one score and do not let a forward band change a backtest band. See [[judging-a-backtest]] and [[testing-a-trading-rule]].
