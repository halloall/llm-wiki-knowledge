---
title: "Same-bar stop-first rule"
summary: "When a stop and a target are both touched in one bar, the backtest assumes the stop is hit first."
sources: [trading/backtest-methods.md, trading/buffy-notes.md]
tags: [trading]
---

OHLC bars do not show the order of prices inside a bar. When both the stop and a target are touched in the same bar, the engine assumes the stop is hit first for all size still open. This is the conservative choice. It can make a trade that would have hit a target first in live trading look like a loss.

Other execution details:

- The entry bar is checked for stop and target touches too, except for close-of-bar entries where checks start on the next bar.
- A stop moved to breakeven after a partial target only becomes active on the next bar.
- A gap through a stop fills at the bar open, which can be worse than the stop price.
- A gap through a target fills at the open, which can be better than the target price.

See [[cost-aware-testing]] and [[backtest-methods]].
