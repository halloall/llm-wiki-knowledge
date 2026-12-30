---
title: "Check price data before a backtest"
summary: "Five data defects that change backtest results, how to detect each one, and the rule to record which data version a result used."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/data-quality.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/data.md, https://github.com/halloall/youtube-trading-credibility/blob/main/scripts/deep_validate.py]
tags: [trading]
---

Price data decides a backtest as much as the rule does. Run the checks below before you trust any result, and write down which data version the result used. See [[judging-a-backtest]] and [[testing-a-trading-rule]].

## Defects to check

### 1. Intraday gaps

Bars can be missing because of exchange downtime, an upstream feed that ends early, or a thin symbol.

- **Detect:** build the expected bar grid from the exchange session open and close (early closes included). Compare it with the stored bars. Count missing bars, gap runs and the longest gap. Do not fill or interpolate the holes.
- **Examples from the project audit:** 5m QQQ had a 173-session hole (13,497 missing bars, longest gap 13,494 bars). 5m BTC-USD had 1,715 missing bars in 34 runs (longest 33.5 h). 1m QQQ was missing two full sessions and 1m SPY was missing the last 14 minutes of a half day.
- **Effect:** a rule that needs continuous bars sees jumps that did not happen, and a gap can turn a stop or entry into a false fill. Prefer a dataset with no holes for the test window, or limit the test to a continuous block.

### 2. Close-only history before the open/high/low era

Old daily history often has `open = high = low = close` and zero volume, because the source reported only a close.

- **Detect:** count bars where `high == low` and bars with zero volume. Check the longest flat run per ticker and the share by decade.
- **Examples:** flat bars were 5.88% of rows in the 1970s, 3.53% in the 1980s and 2.03% in the 1990s, against 0.12% in the 2000s. One ticker had 5,541 flat bars to 1999-12-23.
- **Effect:** any rule that reads open, high, low, a range, a stop or a target gets fake prices on those bars. Use close-to-close returns only on old history, and prefer the era with real OHLC for bar-based rules.

### 3. Unadjusted splits

A split changes the raw price overnight. If `close` is not adjusted, the bar shows a huge fake move.

- **Detect:** flag any single-bar close-to-close move above **25%**. On daily data, compare the `adj_close / close` ratio: if the ratio changes by more than **5%** and the adjusted return stays within 25%, the jump is split-explained. Anything else is unexplained. Intraday data has no split adjustment, so check for splits separately.
- **Examples:** the audit found 1,267 daily jumps above 25%: 21 explained by a split factor and 1,246 not. Two were extreme and almost certainly unadjusted reverse splits: one +886% and one +2,633% where `adj_close` did not change.
- **Effect:** a fake +2,633% bar destroys a return series or creates a trade that never existed. Exclude pre-split periods, apply the split factor yourself, or drop the affected history.

### 4. Two venues for the same asset

Daily and intraday series can come from different sources. They use different close times and different prices.

- **Detect:** for symbols with both daily and intraday data, compare the last intraday close of each day with the daily close. Flag days where they differ by more than **1%**.
- **Examples:** daily BTC-USD came from Yahoo and intraday BTC-USD from Binance. The closes differed by more than 1% on 221 of 3,421 days (max 9.5%), while the 1m series differed on 0 of 348 days. A 5m QQQ gap was filled with bars derived from another source, with existing rows winning on overlap.
- **Effect:** mixing venues makes daily signals and intraday fills inconsistent. Use one venue for both, or say clearly that the test mixes them.

### 5. Adjusted vs raw prices

Adjusted prices remove splits and dividends; raw prices show what traded that day.

- **Detect:** keep both columns and check the ratio `adj_close / close`. Use `adj_close` for return calculations. Use raw `open`, `high`, `low`, `close` for price levels, stops, targets and order logic.
- **Effect:** using raw close across a split gives a false crash. Using adjusted prices as if they were traded prices changes stop distances and gives prices that were never on the tape. State which one the result used.

## Other checks that belong in the same pass

- Exact schema and column types; no duplicate timestamps; rows sorted in time.
- OHLC sanity: `high >= max(open, close)`, `low <= min(open, close)`, `high >= low`, prices above zero, volume not negative.
- Intraday timestamps in UTC and timezone-aware; bars inside session hours and on trading days.
- Record repairs (for example widening high/low to contain open/close) in the data notes; never hide them.

## The rule: record the data version

Every result must name the data version it used. Write these down with the result:

1. **Source and pull time:** venue or API, and the date the data was pulled.
2. **File and range:** stored path, row count, first and last timestamp.
3. **Price type:** adjusted or raw, and which column was used for returns.
4. **Gaps and repairs:** missing bars or sessions in the test window, and any repaired rows.
5. **Version or commit:** the manifest entry, or the repository commit, so another person can load the exact same bars.

The project keeps this in `data/manifest.json` and in the data notes. A result without its data version cannot be reproduced or compared with a later run. When a price file is rebuilt, derived files must be rebuilt too; a SHA-256 hash and row count per price file catch stale results; see [[stale-derived-data]]. An audit with separate code checks the stored numbers; see [[audit-your-own-numbers]]. Public data reuse rules are on [[reusing-public-data]].

Links: [docs/data-quality.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/data-quality.md), [docs/data.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/data.md), [scripts/deep_validate.py](https://github.com/halloall/youtube-trading-credibility/blob/main/scripts/deep_validate.py).
