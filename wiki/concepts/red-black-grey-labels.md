---
title: "Red, black and gray labels"
summary: "What the three channel labels mean, the current count of 6 black, 6 gray and 0 red, each channel's score at 5 bp and 2 bp, and why no channel is red yet."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md, https://github.com/halloall/youtube-trading-credibility/blob/main/data/scorecards/index.json, https://github.com/halloall/youtube-trading-credibility/blob/main/data/scorecards/index.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/scoring/scorecard.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/site/site_builder.py, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md]
tags: [trading]
---

Each tracked trading channel gets one backtest label: red, black or gray. The label comes from the generated scorecards. It is never edited by hand. See [[channel-scoring]] for the full scoring formula.

## What each label means

- **Red list:** creators worth following. There is enough evidence, and their tested rules hold up.
- **Black list:** creators not recommended. Their tested rules lose money or barely break even after costs.
- **Gray:** too little data to judge yet. This is not a verdict.

The site wording is shorter: "Red = good, recommended creators.", "Black = not recommended." and "Gray = too little data, so no verdict."

## Current counts

Computed on 2026-12-30 from `data/backtest/summary.json`: **12 channels = 6 black, 6 gray, 0 red**. The 8 channels with tested rules hold **84 tested claims** and **71,534 trades**. The other 4 channels have no tested rule yet.

The two numbers for each channel are its **score** at **5 bp per side** and at **2 bp per side**, on the 0 to 100 scale. They are not a share of profitable trades.

### Black list (6 channels)

| Channel | Tested claims | Trades | Score at 5 bp | Score at 2 bp |
| --- | ---: | ---: | ---: | ---: |
| PyQuant News | 8 | 3,510 | 16.39 | 20.85 |
| 罗尼交易指南 | 3 | 2,353 | 6.95 | 9.17 |
| The Rumers | 5 | 1,486 | 11.39 | 20.00 |
| Algomatic Trading Database | 4 | 1,288 | 12.39 | 20.44 |
| 投机实验室 | 25 | 27,405 | 0.00 | 0.00 |
| Quantified Strategies | 37 | 34,842 | 0.00 | 0.00 |

### Gray list (6 channels)

| Channel | Tested claims | Trades | Score at 5 bp | Score at 2 bp |
| --- | ---: | ---: | ---: | ---: |
| 已泰 | 1 | 454 | 48.51 | 55.94 |
| The Algorithmic Advantage | 1 | 196 | 58.13 | 60.56 |
| Financial Wisdom | 0 | 0 | n/a | n/a |
| HangukQuant Research | 0 | 0 | n/a | n/a |
| The Inner Circle Trader | 0 | 0 | n/a | n/a |
| Trade with Pat | 0 | 0 | n/a | n/a |

Financial Wisdom, HangukQuant Research, The Inner Circle Trader and Trade with Pat have no tested rule yet. A channel with no tested rule gets a gray label, not a missing page. See [[testable-claim]] for what a claim needs before it can be tested.

### Red list (0 channels)

No channel is red.

## Why no channel is red yet

A channel needs all of this at a cost level:

1. At least **3 counted tested claims** and at least **100 total trades**, or it stays gray on sample size.
2. A channel score of at least **65**.
3. At least **2 counted winning claims**, each with total return above 0 after costs. One winner never makes a channel red.

The scorecard applies the same rule twice: once at **5 bp per side** and once at **2 bp per side**. It writes a separate score and band at each level. The site shows both. A rule that only works at 2 bp is weak; see [[fee-sensitivity]].

No channel meets these conditions at either cost level:

- The two gray channels with tested rules have only **1 tested claim** each.
- All six black channels score below **40**.
- The highest score is The Algorithmic Advantage at **58.13** at 5 bp and **60.56** at 2 bp. It is still below 65, and it has only 1 tested claim.

## Two warnings

**Gray is not a recommendation.** A gray channel has no clear verdict. Do not read it as safe or as a buy signal. It only means the data is not enough or the score is not clear.

**A red label would not be a promise.** Red would mean the tested rules held up at the time of the scorecard. It does not predict future returns, and no result is investment advice.

A red forward band is separate evidence and never changes a backtest label. A red forward band on a black or gray channel is not a recommendation; see [[two-evidence-tracks]].

Links: [docs/scoring.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/scoring.md), [data/scorecards/index.json](https://github.com/halloall/youtube-trading-credibility/blob/main/data/scorecards/index.json), [data/scorecards/index.md](https://github.com/halloall/youtube-trading-credibility/blob/main/data/scorecards/index.md), [src/scoring/scorecard.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/scoring/scorecard.py), [src/site/site_builder.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/site/site_builder.py), [docs/backtest-status.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md).
