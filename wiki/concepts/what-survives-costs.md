---
title: "What holds up after trading costs"
summary: "Across 134 counted rules, 56 pass at both fee levels; longer holds, no fixed price stop and smaller trade samples are hints of survival."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md, https://github.com/halloall/youtube-trading-credibility/blob/main/data/backtest/what_survives.csv, https://github.com/halloall/youtube-trading-credibility/blob/main/site/strategies/what-survives.html]
tags: [trading]
---

In the project repo, **134 counted rules** from 20 of the 24 scorecard channels were tested on **97,321 trades**. Each rule ran at **5 bp per side** and **2 bp per side**. A basis point (bp) is 0.01% of the trade value, so the fee is charged on entry and again on exit. A rule **passes** when its total return after costs is above zero. In this set that is the same as a profit factor above 1. See [[cost-aware-testing]] and [[fee-sensitivity]].

## Headline result

| Result | Rules |
| --- | ---: |
| Pass at 5 bp | 56 |
| Pass at 2 bp | 70 |
| Pass at both | 56 |
| Pass only at 2 bp | 14 |
| Fail at both | 64 |

All 56 rules that pass at 5 bp also pass at 2 bp. Only 14 rules change verdict between the two fee levels, and they pass only at the cheaper 2 bp level. The 134 counted rows contain 124 distinct results: 19 rows in 9 groups repeat the exact result of another counted rule from a different source article. Of the 124 distinct results, 50 pass both.

## Patterns in the 134 rules

**A fixed price stop hurts.** A price stop exits when price reaches a set level. Rules with **no price stop** pass 20 of 27 (median profit factor 2.44 at 5 bp and 2.62 at 2 bp). Rules that stop at the **signal bar extreme**, the high or low of the entry bar, pass 26 of 89. Rules that use that stop plus an **ATR** stop (average true range, a measure of a normal bar's size) pass 6 of 10.

**Hold time matters.** Rules that hold a median of 1 to 2 bars pass 21 of 70. Rules that hold 6 to 10 bars pass 11 of 14, with median profit factor 1.75 at 5 bp and 1.85 at 2 bp. Rules that hold 24 hours or longer pass 54 of 107. Rules that hold less than 24 hours pass 2 of 27.

**A small sample flatters a rule.** Rules with fewer than 100 trades pass 22 of 27. Rules with many trades are more exposed to costs. Passing rules have a median of 148 trades. Failing rules have a median of 435 trades.

**Five-minute bars fail.** None of the 12 five-minute rules pass at both cost levels (0 of 12). Ten trade SPY or QQQ index ETFs, one trades BTC-USD and one trades NQ.

For two counted intraday long rules that fail at both fee levels, see [[intraday-long-rule-fails]].

**No clear effect.** Direction (long or short), asset class (stocks, crypto and others) and daily versus other bars do not show a clear effect on whether a rule passes.

## What this means

This is one dataset over a limited period, on one set of rules. Treat the patterns as hints, not laws. They describe what failed or survived here. They do not predict what a new rule will do. See [[judging-a-backtest]] and [[why-spoken-rules-fail]].

Read the full table at [data/backtest/what_survives.csv](https://github.com/halloall/youtube-trading-credibility/blob/main/data/backtest/what_survives.csv) and the [project result page](https://github.com/halloall/youtube-trading-credibility/blob/main/site/strategies/what-survives.html). The project is [halloall/youtube-trading-credibility](https://github.com/halloall/youtube-trading-credibility).

Numbers on this page come from [docs/scoring.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md), [docs/backtest-status.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md), [data/scorecards/index.json](https://github.com/halloall/youtube-trading-credibility/blob/main/data/scorecards/index.json) and [data/backtest/what_survives.csv](https://github.com/halloall/youtube-trading-credibility/blob/main/data/backtest/what_survives.csv), read on 2027-01-01.
