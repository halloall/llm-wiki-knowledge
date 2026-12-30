---
title: "Reusing public data safely"
summary: "How to pull public Hugging Face datasets and exchange APIs, keep files small with Parquet compression, and keep large files out of normal git history."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/data.md, https://github.com/halloall/youtube-trading-credibility/blob/main/AGENTS.md, https://github.com/halloall/youtube-trading-credibility/blob/main/PLAN.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/marketdb/storage.py]
tags: [tools]
---

Public datasets and free exchange APIs cover most of what a backtest needs. Use them in a way that is legal, repeatable and small enough for a normal repository. Check the content before use with [[check-price-data]].

## Public Hugging Face datasets

Hugging Face hosts public market datasets that need no key for read access.

- Download one file at a time with `uvx hf download <owner>/<dataset> <path> --repo-type dataset --local-dir ./data`. In the project test this worked without a key, with only a warning about unauthenticated rate limits.
- Measured speed from the cloud machine: a 4.5 MB Parquet file took 10.9 s including first-time startup; a 90 MB file took 3.1 s (about 30 MB/s). A read token only helps rate limits when pulling many files.
- Check the schema and time zone before storing. The tested file had `ts` (UTC), `symbol`, `open`, `high`, `low`, `close`, `volume`.
- Check how current the dataset is. The tested dataset ended in October 2026, so recent bars had to be filled from an exchange API or yfinance.
- Check the license. Datasets tagged `other` must not be copied raw into a public repo. Read them from Hugging Face, or keep only derived bars (for example resampled 15m bars) with the source and license recorded. Datasets with an MIT license can be stored, with attribution.
- Record the dataset name, file path, row count, date range and license in the data manifest.

## Exchange data APIs

- **Binance public klines** (`https://data-api.binance.vision`) are free and need no key. Use them for crypto: the project pulls BTCUSDT 5m and 1m and ETHUSDT 4h. `api.binance.com` is geo-blocked in some regions; the `data-api.binance.vision` host worked.
- **Yahoo Finance via yfinance** is free but unofficial. Daily history is long; 1m history is about 8 days and 5m about 60 days. Map symbols explicitly: `DX-Y.NYB` is stored as `DXY`, `EURUSD=X` as `EURUSD`, `CL=F` for crude, `YM=F` for the mini Dow. Do not guess a symbol mapping silently.
- Drop the current open bar so an unfinished bar does not enter a stored file.
- Record the source URL, pull time, request settings and row counts in the manifest, and make each pull reproducible with a script.

## File size limits

- **Up to 100 MB per file:** commit to normal git. The project stores the full dataset in git as 549 Parquet files, 185.8 MB total; the largest file is 39.1 MB.
- **Over 100 MB for a single file:** use a GitHub Release asset, not plain git. Never commit a large single file to normal history.
- **Large public raw data:** keep it on Hugging Face and read it from there; keep only your own pulls and derived bars in git.
- A sparse, blob-filtered clone pulls only the data without the rest of the repo:

```sh
git clone --filter=blob:none --sparse https://github.com/halloall/youtube-trading-credibility.git ytc-data
cd ytc-data
git sparse-checkout set data
```

## Parquet with strong compression for small files

- Store tabular market data as Apache Parquet with **zstd level 17** for full datasets. This cuts a multi-year 5m file to a few MB (for example 983,477 rows of 5m BTC-USD in 21 MB).
- Small tracked samples may use **zstd level 3** to keep the repo small: a 251-row daily sample is about 5 KB per part and a 118-row 5m sample is 3.9 KB.
- Partition by ticker or by interval and symbol, and keep one schema: daily `date, open, high, low, close, adj_close, volume, ticker`; intraday `timestamp, open, high, low, close, volume, symbol`. Never mix intervals in one file.
- Record the compression codec and level in the manifest, with row counts and date ranges.

## Why this matters

A public repo stays fast and legal when data is small, compressed, documented and licensed. Big raw files in git history cannot be removed easily, unclear licenses cannot be undone by a later commit, and a dataset without its pull time and schema cannot be reproduced. See [[testing-a-trading-rule]] for how the data version enters a backtest result.

Links: [docs/data.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/data.md), [AGENTS.md](https://github.com/halloall/youtube-trading-credibility/blob/main/AGENTS.md), [PLAN.md](https://github.com/halloall/youtube-trading-credibility/blob/main/PLAN.md), [src/marketdb/storage.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/marketdb/storage.py).
