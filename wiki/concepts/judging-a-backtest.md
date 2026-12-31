---
title: "Judging a backtest fairly"
summary: "Five checks that keep a backtest honest: random-entry control, walk-forward, costs, a 20-trade minimum and the multiple-testing count."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md, https://github.com/halloall/youtube-trading-credibility/blob/main/data/backtest/summary.json, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/strategies/macd-triple-divergence-results.md]
tags: [trading]
---

A good-looking profit is not enough. These checks decide whether a result is evidence or luck. First check that the claim is testable under the current rule; see [[testable-claim]]. Then check the stored price data for gaps, close-only history, splits and venue mismatches; see [[check-price-data]]. Public data reuse rules are on [[reusing-public-data]]. An independent audit that does not import the engine can reproduce the numbers and catch bugs in other tracks; see [[audit-your-own-numbers]] and [[stale-derived-data]]. See [[random-entry-control]], [[out-of-sample-testing]], [[cost-aware-testing]], [[multiple-testing]] and [[same-bar-stop-first]].

## 1. Random-entry percentile control

Each tested spec runs against **200 random-entry runs**. Each random run has the same number of trades, the same long/short mix, the same hold-time multiset and the same stop-distance fractions as the real trades. It picks entry bars at random in the same data window, exits after the matched hold time, and uses no stops or targets.

It is a timing test, not a p-value. It asks whether the actual entry timing beat random dates with similar exposure. It does not test the exit rule or the stop rule.

Examples: [[btc-daily-outside-bar]] reached the 96.0th percentile. [[buy-every-day-control]] reached 41.5, and [[btc-1h-ema-adx-stoch-rsi]] reached 36.5. A 36th or 41st percentile is not evidence of an edge.

## 2. 70/30 walk-forward

Walk-forward is a single **70/30 time split**: fit or inspect on the first part, check on the later part. Each calendar-year row also restarts with fresh equity and closes any open position at the year-end close.

Examples: [[btc-daily-outside-bar]] returned +7.34% in-sample and +7.04% out-of-sample. [[tsla-qullamaggie-partial-sell]] returned +35.61% in-sample and -5.38% out-of-sample. [[buy-every-day-control]] returned +50.32% in-sample and -10.90% out-of-sample.

## 3. Costs and slippage always on

Every backtest result used for scoring is net of:

- **0.05% fee per side** (taker fee), on entry and exit notional.
- **1 tick of adverse slippage per fill**: $0.01 for BTC and TSLA.
- Fixed risk of **1% of current equity** to the initial stop, with notional capped at **1x equity** (no leverage, no margin).
- No borrow costs, funding, futures basis, taxes, partial fills or price adjustments. Short results are therefore optimistic.

Costs change the answer. The `macd-triple-divergence` 15m test made 3,272 trades and returned **-96.6% with costs** versus **-11.8% without costs**. See the [results table](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/strategies/macd-triple-divergence-results.md). Test at two fee levels and treat a rule that only works at the lower fee as weak; see [[fee-sensitivity]]. For the pattern across a sample of rules, see [[why-spoken-rules-fail]]. For the traits of rules that pass at both fee levels, see [[what-survives-costs]].

## 4. A 20-trade minimum

A row counts as a tested claim only when it has `status: done`, its own spec, at least **20 trades**, and is not a later duplicate in the same test set. Small samples do not count, even with a big return:

- `bc70096a4b6f2493` SPY 1d: 17 trades, -1.33%, percentile 47.0% — not counted.
- `318537e983c70a24` BTC-USD 1d: 9 trades, -9.06% — not counted.
- `38c841fa9b3a680e` BTC-USD 4h: 11 trades, +1371.50%, percentile 53.5% — not counted.

## 5. The multiple-testing count

When many rules are tested, one lucky high percentile is more likely. Let `N` be the number of `done` rows in the summary that have a random-control percentile. Every backtest attempt counts, including duplicates and rows excluded for having fewer than 20 trades. For a raw percentile `p`:

$$p_{adj} = \max(0, 1 - N(1 - p))$$

Each extra rule tested lowers every adjusted percentile, so the bar rises for all of them. The latest summary on 2026-12-29 has **138 specs = 68 done, 5 no signal, 65 blocked**, so **N = 68**. The scorecard counts **59 tested claims** with **40,393 trades**. Testing the same rule from the same video again also costs 5 points per extra repeat, capped at 20 points per channel. See [[channel-scoring]] and [[scoring]].

The current bands and scores are generated in `data/scorecards/index.md`; see [[red-black-grey-labels]] for the current channels and [[two-evidence-tracks]] for the separate forward-call track.

Links: [docs/backtest-methods.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md), [docs/scoring.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md), [data/backtest/summary.json](https://github.com/halloall/youtube-trading-credibility/blob/main/data/backtest/summary.json).
