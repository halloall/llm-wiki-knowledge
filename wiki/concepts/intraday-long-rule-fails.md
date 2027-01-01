---
title: "Naive intraday long rules fail after costs"
summary: "Two simple intraday long rules from 投机实验室 lose badly at 5 bp and still lose at 2 bp; many trades let fees and slippage compound."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/strategies/2451b597e3e2f822.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/strategies/b197b088eb6d3014.md]
tags: [trading]
---

Two simple intraday long rules from 投机实验室 (Speculation Lab) were tested and fail. One trades QQQ on 5-minute bars and one trades GLD on 15-minute bars. Both are long only. The project ran each rule at **5 bp per side** and at **2 bp per side**. A basis point (bp) is 0.01% of the trade value, charged on entry and again on exit. See [[fee-sensitivity]] and [[cost-aware-testing]].

## Results

| Rule | Trades | Profit factor at 5 bp | Return at 5 bp | Profit factor at 2 bp | Return at 2 bp | Random-trade percentile |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| QQQ 5m long | 1,742 | 0.4283 | -87.67% | 0.6508 | -64.92% | 3.5% |
| GLD 15m long | 2,346 | 0.5566 | -90.51% | 0.7911 | -61.26% | 46.0% |

**Both rules lose badly at 5 bp.** A profit factor below 1 means the rule loses more on losing trades than it wins on winning trades. The QQQ rule returns -87.67% and the GLD rule returns -90.51%.

**Both rules still lose at 2 bp.** The lower fee makes the loss smaller, but the profit factor stays below 1 and the return stays deeply negative. A cheaper fee assumption does not turn either rule into an edge.

**The random-trade percentile is weak.** The test compares the rule with random entries. The QQQ rule is at 3.5%, which is worse than almost all random runs. The GLD rule is at 46.0%, near the middle and not better than random. See [[random-entry-control]].

## Why trade count matters

These rules make **1,742** and **2,346** trades. Every trade pays a fee on entry and on exit, plus slippage. A small cost per trade grows into a large drag over thousands of trades. That is why a rule can look acceptable before costs and fail badly after costs. See [[cost-aware-testing]] and [[why-spoken-rules-fail]].

## Lesson

Test every rule with costs included, and report results at two cost levels. Do not treat a lower fee as a rescue when a rule still loses at both levels. Check the trade count too: short bars and many trades give fees and slippage more chances to compound. See [[what-survives-costs]] and [[judging-a-backtest]].

Results are from the project [halloall/youtube-trading-credibility](https://github.com/halloall/youtube-trading-credibility). See [docs/backtest-status.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md) for the result table.
