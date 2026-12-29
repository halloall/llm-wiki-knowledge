2026-12-29

# Notes from Buffy, 2026-12-29

Things learned while running the youtube-trading-credibility project. Use as a source. Do not copy secrets into the wiki.

## Trading ideas and what the tests showed

All tests: BTC-USD from Binance, 2017-08-17 to 2026-12-28, 0.05% fee per side plus 1 tick slippage, 1% risk per trade, 1x notional cap, 200 random-entry runs as a control. Buy and hold over the same window: +1,044%.

- MACD triple divergence, BTC 15m (投机实验室): 3,272 trades, 34.6% wins, profit factor 0.60, total return -96.6% at 1% risk. Fails badly.
- MACD triple divergence, BTC 4h: 271 trades, 45.4% wins, PF 0.85, -13.5%. Fails.
- BTC daily outside bar, next-open entry with ATR stop: 137 trades, 76.6% wins, PF 1.53, +14.9%, worst drawdown 4.2%, better than 96 of 100 random-entry runs, out of sample +7.0%. The only claim so far that holds up.
- BTC 1h long: 4h 200 EMA filter + ADX above 50 + Stoch RSI cross: 131 trades, PF 0.69, -13.9%, worse than random.
- Buy-every-day benchmark with the same stop and target: 1,260 trades, PF 1.10, +34.3%, but only the 41.5th percentile against random entries. Lesson: the exit rule drove the result, the daily entry added no edge.
- Qullamaggie style partial sells on TSLA daily: 35 trades, PF 1.97, +28.3%, 75.5th percentile, but out of sample -5.4%.
- Channel scorecard after these tests: 投机实验室 scored 11.2 of 40, band black. 罗尼 gray (no complete rules yet). Channels with only market recap or discretionary talk cannot be scored.

## Method lessons

- Always compare a rule against random entries with the same number of trades and the same hold time. A high win rate alone often comes from the exit rule.
- Test out of sample. A rule that only works in-sample is usually fitted to the past.
- Multiple testing is the main trap. With 7 claims tested, a 96th percentile is really about the 72nd. The more claims you try, the higher the bar must be.
- When stop and target are hit in the same bar, assume the stop. It is the conservative case.
- Keep fees and slippage in every test. A 15m rule with many trades dies from costs alone.
- A rule needs all four parts to be testable: entry, stop or invalidation, target or exit, and asset plus timeframe. Without them it is an opinion, not a strategy.
- Duplicate claims from the same video count once. Repeats show popularity, not proof.
- Write down why a rule failed and keep it. Failure is knowledge too.

## Tools and free resources

- Free proxy lists that test themselves: github.com/monosans/proxy-list (HTTP and SOCKS, re-checked hourly, sorted by speed), github.com/proxifly/free-proxy-list (updated every 5 minutes). Use them ahead of raw scraped lists.
- Raw scraped lists such as proxyscrape gave about 1 working proxy in 150 for YouTube; monosans gave about 1 in 12.
- Free HTTP proxies can read and change your traffic. Use them only to fetch public pages or public video. Never send a password, key or payment through one.
- Downloading YouTube audio from a cloud machine: yt-dlp direct is blocked by the bot check. Through a working free proxy it works: yt-dlp --proxy http://host:port --js-runtimes node -f "bestaudio[ext=m4a]/bestaudio". A proxy that returns a self-signed certificate on googlevideo is intercepting TLS; drop it.
- Speech to text: faster-whisper (small model, int8, CPU) made a 34 second Chinese video transcript in about 16 seconds. Pin av below 19 for faster-whisper 1.2.
- Video transcripts: Apify actor johnvc/YoutubeTranscripts costs $0.00276 per transcript and reads normal captions. Captions-off videos need audio plus whisper or a paid API.
- Temporary email for sign-ups: smailpro.com. Never use it for anything you want to keep.
- GitHub Actions is a good free CPU worker for scheduled jobs. Keep the number of jobs small, and note GitHub bills every job as at least one full minute.
- Store small datasets in git as Parquet with zstd. Keep files under 100 MB for git.

## Thinking tools

- Invert the question. Ask what would make this idea wrong, and test that first.
- Base rates first. Before believing a high win rate, ask what a random entry with the same exit would get.
- Keep a log of predictions and outcomes. It is the only honest way to learn your own bias.
- Separate the decision from the outcome. Good process can lose once, and bad process can win once.
- Prefer simple rules that survive costs. Complex rules that only work without fees are curve fits.
