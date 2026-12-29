---
title: "Backtest summary (2026-12-29)"
summary: "The results table for 15 shortlist specs: 7 done and 8 blocked, with all key metrics per claim."
sources: [trading/backtest-summary.md]
tags: [trading]
---

**What it claims:** the generated summary from 2026-12-29T05:06:17+00:00. Total specs 15; done 7; blocked 8; not run 0. Rows are sorted by random-control percentile, high to low, with blocked rows last.

**Evidence:** the table gives, for each claim, channel, asset, timeframe, `rule_source`, trades, win rate, profit factor, total return, max drawdown, random-control percentile, in-sample and out-of-sample returns, and status. It also lists each blocked spec with its blocker (`rule` or `data`) and the missing data.

**Limits:** the two TSLA rows are the same test. The summary has no multiple-testing correction. Blocked rows are not results. It is a small set of claims and not investment advice. See [[backtest-methods]].

**Pages it supports:** [[btc-daily-outside-bar]], [[macd-triple-divergence]], [[btc-1h-ema-adx-stoch-rsi]], [[buy-every-day-control]], [[tsla-qullamaggie-partial-sell]], [[testable-rule]] and [[backtest-results]].
