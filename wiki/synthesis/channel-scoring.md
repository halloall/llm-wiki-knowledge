---
title: "Channel scoring and the red, black and gray bands"
summary: "How a trading channel is scored from counted claims and why 投机实验室 scored black after six tested claims."
sources: [trading/scoring.md, trading/buffy-notes.md, trading/backtest-summary.md]
tags: [trading]
---

The scoring rules from [[scoring]] turn backtest rows into one score and a band for each channel. The generated scorecards are outputs only and must never be edited by hand.

## What counts as a tested claim

A row counts when:

1. It has `status: done` and its own spec file.
2. It has at least 20 trades.
3. It is not a later duplicate in the same test set.

A test set is the same source video URL, the same executable rule blocks, and the same asset, timeframe, venue, side and entry timing. When two done rows share a test set, the smaller `claim_id` counts; the later row is marked `counted: false`.

## Claim score

Each metric becomes a 0 to 100 component, then the weights are applied:

| Component | Weight |
| --- | ---: |
| Profit factor | 25% |
| Total return after costs | 20% |
| Max drawdown | 15% |
| Adjusted random-control percentile | 25% |
| Out-of-sample return | 15% |

The percentile component uses the adjusted percentile from the multiple-testing correction: $p_{adj} = \max(0, 1 - N(1 - p))$, where $N$ is the number of done rows with a percentile. See [[multiple-testing]].

A claim is a winning claim when total return after costs is above 0.

## Channel score

The channel score is the trade-weighted mean of its counted claim scores: `base = sum(claim_score * claim_trades) / sum(claim_trades)`.

Testing the same rule from the same video more than once costs 5 points per extra repeat, capped at 20 points per channel: `channel_score = max(0, base - duplicate_penalty)`.

## Band decision

The decision runs in this order:

1. If there are no counted claims, fewer tested claims than the minimum (default 3), or fewer than 100 total trades: **gray**.
2. Else if the score is below 40: **black**.
3. Else if the score is at least 65 and there are at least 2 counted winning claims: **red**.
4. Else: **gray**.

One winning claim never makes a channel red. A channel with a score between 40 and 65, or fewer than 2 winning claims, is gray. Every channel row states one sentence for its band. Blocked rows are not tested and are not scored.

## 投机实验室 result

After the 2026-12-29 tests, 投机实验室 scored **11.2 of 40** with band **black**, per [[buffy-notes]]. It had six counted tested claims: the seven done rows minus one duplicate TSLA pair. The notes do not explain the "of 40" scale; the scoring doc defines a 0 to 100 claim score and a channel score on the same scale. This is an open mismatch between the two sources.

The six claims are [[btc-daily-outside-bar]], [[macd-triple-divergence]] (15m and 4h), [[btc-1h-ema-adx-stoch-rsi]], [[buy-every-day-control]] and [[tsla-qullamaggie-partial-sell]]. Only one of them held up in a full sense, and that is why the channel still lands in the low band.

罗尼交易指南 is gray because it has no complete rules yet: its one spec is blocked by rule detail. Channels with only market recap or discretionary talk cannot be scored. See [[backtest-results]].

## Latest scorecard (2026-12-29)

The generated scorecard covers 59 tested claims and 40,393 trades. On the 0 to 100 scale defined in `docs/scoring.md`, 投机实验室 is black at 2.21 with 20 tested claims and 25,739 trades; Quantified Strategies is black at 18.91 (23 claims, 6,900 trades), The Rumers black at 14.53 (3, 870), 罗尼交易指南 black at 6.95 (3, 2,353), PyQuant News black at 31.23 (7, 3,528), Algomatic Trading Database gray at 24.39 (2, 807), The Algorithmic Advantage gray at 58.13 (1, 196) and HangukQuant Research gray (0). The "11.2 of 40" line in [[buffy-notes]] is an older note and not the 0 to 100 scale; the scorecard does not use a 40-point scale.

Forward bands are a separate track record and never change a backtest band. PyQuant News, Quantified Strategies and The Rumers stay black on the backtest yet have red forward bands at some horizons. See [[two-evidence-tracks]].

For the current channels in each band, with their scores at 5 bp and 2 bp, see [[red-black-grey-labels]].
