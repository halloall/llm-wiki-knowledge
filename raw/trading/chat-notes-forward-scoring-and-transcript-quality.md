# Project chat notes: forward-return scoring coverage and transcript quality check

Source: two Freebuff Code chats in the youtube-trading-credibility project, 2026-12-29. Figures are as reported in those chats on that date.

## Forward-return scoring coverage

- Added `config/asset_aliases.yaml` and `src/forward/aliases.py`: common names, tickers with and without `$`, indices (SPY, QQQ, DIA, IWM), crypto (BTC-USD, ETH-USD), gold and oil (GLD, USO), and Simplified and Traditional Chinese names. Ambiguous text stays empty and records why. No ticker is guessed.
- Added 3 daily series through `scripts/build_daily.py` (yfinance, Parquet zstd 17): DIA, IWM, ETH-USD. 3 files, 497,602 bytes.
- `src/forward/scorer.py` gained alias resolution, exclusion reasons, per-horizon outcome counts and deduplication. `data/forward/excluded_claims.json` stores the reason for every excluded claim.
- Counts: 5,759 claims checked, 2,306 directional. With the alias map 823 directional claims have a stored daily ticker, up from 431. Eligible calls before dedup 531, dedup removed 48, remaining 483.
- Date source split: claim 212, video 271, post 0, none 371.
- Dedup rule: one call per idea per video or post; the repeat count is kept. Removed by channel: Quantified Strategies 3, The Algorithmic Advantage 2, The Inner Circle Trader 1, The Rumers 10, 投机实验室 17, 罗尼交易指南 15.
- Per-horizon outcomes (scored / no asset / no date / unknown ticker / no price on that date): 1w 444 / 1,468 / 371 / 15 / 39; 1m 358 / 1,468 / 371 / 15 / 125; 1q 213 / 1,468 / 371 / 15 / 270; 1y 53 / 1,468 / 371 / 15 / 430.
- 155 of the 1,468 no-asset claims are ambiguous and carry a reason. The 15 unknown tickers named TSM, DXY, DOGE, SOL, BNB, TLT.
- Every tracked channel got a summary row at all four horizons (n, hit rate, mean excess return against SPY or BTC-USD); rows under 30 calls marked thin.
- The site states that a forward hit rate is a separate track record and does not move a channel's red/black/gray band on its own.
- Most 1-quarter and 1-year cells are empty because the calls are recent and still open, not because channels are missing.

## Transcript quality check

- Added `src/youtube/quality.py`, `scripts/youtube/check_quality.py`, `.github/workflows/transcript-quality.yml`, tests, and a claim-runner change.
- It never edits or deletes a transcript. It writes only `data/youtube/quality_report.json`, `quality_report.md` and a side file `data/youtube/quality_flags.json` keyed by video id. The catalog is not changed.
- Flags: `empty` under 50 chars; `too_short` under 40 chars per minute for CJK text or 120 chars per 60 seconds for Latin; `truncated` when the last segment ends more than 60 s before the duration; `repetitive` when one sentence of 20 or more chars repeats at least 5 times and is at least 20% of the text.
- Claim extractor: skips transcripts flagged `empty`; lowers confidence by 0.2 (floor 0) for `too_short` and `truncated`.
- Real output over 637 stored transcripts: 6 flagged, all real (2 `too_short` in XTrader videos, 4 `truncated` in The Inner Circle Trader); 0 `empty`, 0 `repetitive`.
- A low flag count is a real result. Without the length and share filter the `repetitive` rule gave 73 false positives from normal speech fillers such as "Yeah." or "Look at that.".
- A video quoted in the docs, `946sFU0XHCc`, was not in the stored transcripts: it is captions-off and its text came from a one-off API test. The docs line was corrected so nobody trusts a number that was never stored.
- Added a `--since` flag so the weekly run can check only transcripts stored after a date.
