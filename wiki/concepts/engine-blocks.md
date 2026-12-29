---
title: "Engine blocks worth having"
summary: "Reusable backtest rule blocks built for real claims, with their constants and the test results they produced."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/src/backtest/defaults.py, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md]
tags: [trading]
---

These blocks were built because real claims needed them. Claim-specific settings (HMA period, MACD fast/slow/signal, divergence lookback, N for the calendar rule) are never defaulted; the constants below are structural bounds or documented defaults in `src/backtest/defaults.py`.

| Block | Engine names | Constants | Example spec and result |
| --- | --- | --- | --- |
| Monthly last-N trading day entry and exit | `calendar_entry`, `calendar_exit` with `rule: nth_last_trading_day`, `month: any` | `MONTH_TRADING_DAY_MAX = 23` | `9c5f8d684510157a`, SPY 1d, fifth-last entry and third trading day next month exit: 407 signals, 4 rejected, 403 trades, 21.84% win rate, PF 0.854, -25.53%, max DD 33.92%, random pctl 22.5%, IS -20.83% / OOS -5.41% |
| Two-leg sequential position | `sequential_legs`, `sequential_legs_exit`, stop `sequence_none`; nested entries `futures_expiration_entry`, `calendar_entry`, `after_previous_exit`; nested exits `futures_expiration_exit`, `calendar_exit`, `time_exit` | `SEQUENTIAL_LEG_COUNT = 2`, `SEQUENTIAL_TIME_EXIT_MAX_BARS = 250` | `ccef35102b853e9f`, USO 1d: 498 trades, 51.41% win rate, PF 1.031, +17.20%, max DD 35.98%, pctl 92.5%, IS +12.82% / OOS +3.88% |
| Hull moving average trend and exit | `hma_trend`, `hma_exit` | `HMA_MIN_PERIOD = 2`, `HMA_HALF_DIVISOR = 2`, `HMA_SQRT_ROUNDING = "nearest"` | Settings required from the claim; `6bfc9527805424f0` stays blocked because the post gives no HMA period |
| MACD histogram hook | `macd_hist_hook`, `macd_hist_hook_exit` | `MACD_HOOK_MIN_PULLBACK_BARS = 1` | `fast`, `slow`, `signal` and `pullback_bars` required; `6bfc9527805424f0` also gives no MACD settings |
| RSI divergence with causal pivot lookback | `rsi_divergence`, `rsi_divergence_exit` | `RSI_DIVERGENCE_MIN_LOOKBACK = 2` | `rsi_period` and `lookback` required; signal is emitted on `pivot + lookback`, not at the pivot |
| VIX term structure | `vix_term_entry`, `vix_term_exit` | none (claim thresholds explicit) | `7388f86b6412614c`, VIXY 1d short: 196 trades, +43.94%, pctl 92.5% |
| FOMC-date entry with 13:00 ET exit | `fomc_entry`, `time_of_day_exit` | `MULTI_DAY_LOW_LOOKBACK = 5`, `FOMC_EXIT_TIME_ET = "13:00"` | `b7a254a0e673c208`, SPY 5m: `status: no_signal`, 0 trades in the stored 60-session window |
| Weekly and monthly resampling | daily loader resampling in the engine | none; partial buckets kept and counted | `6402cb3dff051450` SPY monthly: 24 trades, +85.46%, pctl 83.5%; `fd12780896a2a9cc` SPY weekly: 75 trades, +18.08%, pctl 63.0% |
| Pair flip | `pair_flip` | none; stated opening leg | `3036b5f78d82e0a8` long SPY / short TLT: 586 trades, -39.43%, pctl 15.0%; duplicate `c0db376fafd2b387` not counted |

## Details that matter

- **Monthly last-N calendar:** dates are matched on stored daily trading bars, so holidays are respected. N is 1 to 23 and comes from the claim. For `9c5f8d684510157a` the claim gives no stop, so the documented default signal-bar extreme stop is used (`rule_source: mixed`, `interpretation: default`).
- **Two-leg sequential:** each leg is a separate all-in 1x close-fill position with the same 0.05% fee and 1-tick slippage model. Trades carry `leg: leg1|leg2`, and the random control matches the actual leg side mix and hold-bar multiset. In `ccef35102b853e9f`: leg 1 short 249 trades, 122 wins, 49.00% win rate, PF 1.0135, +11.40%, +$451.33; leg 2 long 249 trades, 134 wins, 53.82% win rate, PF 1.0572, +5.21%, +$1,268.57.
- **Hull MA formula:** `WMA(2 * WMA(period/2) - WMA(period), round(sqrt(period)))` with half `period // 2` and nearest rounding. `period` and relation (above/below/rising/falling) are explicit.
- **MACD histogram hook:** `pullback_bars` declining histogram bars followed by a rising histogram bar (bearish is the reverse). Optional direction (`auto`/bullish/bearish) and line side (any/above_zero/below_zero).
- **RSI divergence:** swing pivots use `lookback` bars on each side. Bullish is a lower price low with a higher RSI low; bearish is a higher price high with a lower RSI high. Confirming on `pivot + lookback` keeps it causal. The three ProRealCode specs (`3122c5dca91047d0`, `ab029c390a2674bd`, `e6f037e942fc87b0`) stay blocked because the indicator's plot, pivot lookback and ±1 exit are undefined.
- **VIX term structure:** SPY RSI threshold plus VIX < VIX3M contango entry, short VIXY as primary, exit when RSI crosses above its level or VIX > VIX3M backwardation. SPY, VIX and VIX3M are auxiliary series.
- **FOMC entry:** enter SPY at the prior trading day's close when it is at the 5-day closing low and avoid 10/20-day closing highs; exit at 13:00 ET the next day. Dates come from `config/fomc_decision_dates.json`: 48 decision dates 2021-2026 from the Federal Reserve Board, no guessed dates. In the stored 60-session SPY 5m window, neither Oct 27 nor Dec 8 was at the 5-day closing low, so no signal fired.
- **Weekly/monthly resampling:** daily bars are grouped by calendar month or ISO week and aggregated causally (open first, high max, low min, close last, volume sum). Partial buckets at the start and end are kept and counted, not filled.
- **Pair flip:** two positions share one signal and rebalance schedule, one position per leg, costs on every fill, and a pair random-entry control. The second spec of the same article is flagged as a duplicate by the scorecard.

Tests: `tests/test_backtest_specialist_blocks.py` (7 passed) and `tests/test_backtest_resample_pair_fomc.py` (10 passed). Full results and blocked reasons are in [docs/backtest-status.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-status.md). See [[judging-a-backtest]] for the scoring rules and [[testing-a-trading-rule]] for how specs are written.

Links: [src/backtest/defaults.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/backtest/defaults.py), [docs/backtest-methods.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/backtest-methods.md), [tests/test_backtest_specialist_blocks.py](https://github.com/halloall/youtube-trading-credibility/blob/main/tests/test_backtest_specialist_blocks.py), [tests/test_backtest_resample_pair_fomc.py](https://github.com/halloall/youtube-trading-credibility/blob/main/tests/test_backtest_resample_pair_fomc.py).
