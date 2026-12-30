# Knowledge wiki

What we learned while building and testing trading ideas: tested trading rules, method lessons, tools and thinking tools. See [[index|the index]] for every page.

- **Tested rules:** of seven done backtests on 2026-12-29, only [[btc-daily-outside-bar]] held up so far. [[macd-triple-divergence]], [[btc-1h-ema-adx-stoch-rsi]] and [[tsla-qullamaggie-partial-sell]] failed, and [[buy-every-day-control]] shows how the exit rule can carry a result. Start with [[backtest-results]].
- **Method lessons:** [[out-of-sample-testing]], [[random-entry-control]], [[multiple-testing]], [[cost-aware-testing]], [[testable-rule]], [[testable-claim]] and [[same-bar-stop-first]]. [[counting-one-idea-once]] says why repeats are merged before testing; [[claim-merging-keys]] lists the fields that must match. [[audit-your-own-numbers]] shows what an independent audit reproduced and what it still caught; [[stale-derived-data]] explains why a rebuilt price file needs a hash and row count guard.
- **Testing rules yourself:** [[testing-a-trading-rule]], [[engine-blocks]], [[judging-a-backtest]], [[two-evidence-tracks]] and [[what-creators-leave-out]].
- **Costs and failure:** [[fee-sensitivity]] shows why to test at two fee levels; [[why-spoken-rules-fail]] explains why most rules fail after costs.
- **Forward calls and blocks:** [[forward-bands]] scores dated calls on a separate track; [[blocked-for-missing-number]] explains how to record a rule that lacks a number.
- **Scoring:** [[channel-scoring]] explains the red, black and gray bands and why 投机实验室 scored black after six tested claims; [[red-black-grey-labels]] gives the current 6 black, 6 gray and 0 red channels with their scores at 5 bp and 2 bp.
- **Data and transcripts:** [[check-price-data]] covers the checks to run on price data before a backtest; [[reusing-public-data]] covers public datasets, exchange APIs, compression and file limits; [[free-proxy-pools]] covers safe crawling; [[free-proxy-limits]] covers what a 10% success rate means for a large queue; [[transcript-sources]] covers the caption, download and speech-to-text order.
- **Text and rules:** [[chinese-trading-text]] covers the Chinese text traits that break keyword matching; [[youtube-caption-access]] explains the cloud-IP block, PO tokens and the slow speech-to-text fallback; [[keep-quotes-verbatim]] says why the stored quote is never changed; [[one-field-short-rules]] says how to record a rule that misses one field; [[reading-the-text-before-guessing]] says a missing number must come from the creator's own words; [[not-a-rule]] explains why case studies and position updates are kept with a reason.
- **Tools:** [[yt-dlp-free-proxy]], [[monosans-proxy-list]], [[proxifly-list]], [[faster-whisper]], [[apify-transcripts]] and [[smailpro]].

The wiki started from the [[buffy-notes]], [[backtest-methods]], [[backtest-summary]], [[scoring]] and [[youtube-download-sources]] sources. Nothing here is investment advice.
