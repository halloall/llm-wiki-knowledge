---
title: "What creators leave out"
summary: "The missing-parameter patterns that block backtests, with counts from the blocked-spec table and a checklist for creators."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md]
tags: [trading]
---

On 2026-12-29 the summary had **138 specs: 68 done, 5 no signal, 65 blocked**. The blocked totals were **59 rule, 3 indicator, 3 both, 0 data-only**. Blocked specs are not results. Most of the rule blockers are missing numbers or no executable action. See [[blocked-for-missing-number]] for how to record a block and why it matters, and [[testing-a-trading-rule]] for the full method.

## Missing-parameter patterns and counts

The first four counts are from the small-block count study in `docs/backtest-status.md`. The last three are counted from the 65-row blocked table in the same file, using the wording of the reasons: specs whose reason names a missing RSI level or threshold, a missing stop or stop distance, and an entry that is not executable or has no executable condition, action or trigger.

| Missing detail | Blocked specs | Example from the table |
| --- | ---: | --- |
| SMA periods | 7 | `77c49dd516ddb9d9`: article names an SMA crossover but does not state the short or long period |
| Bollinger band width or parameters | 4 | `82b09a70151586df`: no band period/width, no middle-average period, no exit rule |
| ADX threshold | 1 | `f23b2e4713493d16`: ADX entry condition has no numeric threshold |
| RSI level | 4 | `070a4f933a35ffed`: "RSI 9 is simply the best level" but no entry threshold or direction |
| Stop distance | 11 | `9d27f260b2d41899`: no RSI period, entry trigger, stop distance or timeframe |
| No executable entry | 11 | `2d7fd8dac1e3bcf9`: entry rule is only a generic mention with no executable condition |
| Named-price breakout (no numeric level) | 1 | quote names a breakout above an undefined level |

Other blocked table rows add: missing asset or timeframe (`1ba34fb5609c1898`), missing direction (`1d95ad66bb2012ee`, `8e845fcbc489dd7e`), a placeholder instead of a number (`f6f28751b9f7c62d`: "high X days ago"), undefined custom indicators (the three ProRealCode RSI Divergence specs), and order-flow, options/GEX or value-area rules with no engine block.

Some gaps are engine gaps, not creator gaps. The monthly last-N calendar rule and the two-leg sequential rule were unblocked with new blocks and ran (`9c5f8d684510157a`, `ccef35102b853e9f`). HMA, MACD histogram hook and RSI divergence blocks now exist, but specs whose post gives no period or no lookback still stay blocked. See [[engine-blocks]].

## A checklist for creators

To make a rule testable, state all of these:

1. **Asset and timeframe.** Name the ticker, index or proxy, and the bar size (for example SPY daily, QQQ 5m).
2. **Direction.** Long, short or both, and how the rule decides.
3. **Entry.** The exact condition with numbers: indicator, period, threshold, trigger bar and entry timing (next open, close, or a clock time).
4. **Exit.** The exit condition or time exit, with numbers.
5. **Stop and target.** The stop price formula or distance, and any target or time exit. If there is no stop, say so.
6. **Indicator settings.** Every value a program needs: SMA/EMA periods, Bollinger period and width plus standard-deviation type, ADX period and threshold, RSI period and level, HMA period and formula, MACD fast/slow/signal and histogram pullback length, divergence pivot lookback and confirmation bar.
7. **Test setup if you claim results.** Data venue, bar alignment, fees and slippage, position sizing, test window and trade count.

A rule with entry, exit, asset and timeframe can be scored, but a backtest still needs the executable spec details listed in [[testing-a-trading-rule]]. See [[backtest-methods]] for how we mark mixed readings and defaults.

Links: [docs/backtest-status.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md), [docs/backtest-methods.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md), [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md).
