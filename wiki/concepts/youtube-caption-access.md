---
title: "YouTube caption access in 2026"
summary: "Why cloud IPs get LOGIN_REQUIRED on YouTube, what a PO token is, and why audio download plus speech-to-text is the slow last fallback."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-extraction.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-download-sources.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/ytdlp.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/whisper.py, https://github.com/yt-dlp/yt-dlp/wiki/PO-Token-Guide]
tags: [tools]
---

In 2026 a cloud machine cannot read most YouTube watch or player pages directly. RSS feeds and flat channel upload lists still work, but metadata, captions and audio requests return `LOGIN_REQUIRED: Sign in to confirm you're not a bot`. Plan around that block. See [[transcript-sources]] for the full fallback order.

## What the cloud block looks like

Two cloud IPs were tested on 2026-12-28 and 2026-12-29: a cloud VM and a GitHub Actions runner in Azure `eastus2`. Both got the same result:

- RSS feeds and flat channel listings worked.
- Every watch or player request failed with `LOGIN_REQUIRED: Sign in to confirm you're not a bot`. This hit all yt-dlp player clients, `youtube-transcript-api` and the direct watch page.
- The script stops after **3 blocked videos** and exits with code 3, after saving the catalog and listings that did work.

A block is not proof that a video has no captions. Leave the caption state unknown and let a transcript API or a later route handle the video. See [[transcript-sources]].

## What a PO token is

A **PO token** (proof of origin) is a short-lived token that the YouTube web client obtains after a client-side BotGuard check, using the client's visitor data. The client sends it with player requests to show the request came from a real browser session. Some clients and streams require a valid token; the [PO Token Guide](https://github.com/yt-dlp/yt-dlp/wiki/PO-Token-Guide) in the yt-dlp wiki lists which clients need one and how tools handle it. A missing or wrong token can give missing formats, an empty player response, or the same sign-in check.

The project does not solve the block with tokens or cookies. It treats the block as a routing decision: use a hosted transcript service for captions, a residential IP when available, or audio through a proxy pool. Tokens are not stored in this wiki or in the repo. See [[free-proxy-pools]].

## The audio + speech-to-text fallback and its cost in time

When captions and hosted transcript APIs are not available, the last route is audio plus [[faster-whisper]] on CPU. It costs wall time, not requests.

- **Transcription speed:** faster-whisper `small`, `int8`, CPU runs at about **0.5x realtime**. A 34-second Chinese video took about 16 seconds; a 392-second video took about 3 to 4 minutes.
- **Queue size:** one project queue held 439 videos = **156 hours of audio** (average 21 minutes per video, some 2.4 to 4.2 hours). On one CPU worker that is roughly **300 hours** of compute.
- **Long videos:** videos over 90 minutes are clipped to the first 45 minutes and flagged `partial`. A single long video can exceed a 5-minute batch, and GitHub Actions bills each job as at least one full minute.
- **Download time:** free proxies are slow and most fail. A clean pool refresh tested 650 proxies and only 13 reached YouTube. A 20-minute proxy-led batch produced 2 videos (8.7 audio minutes) in 7.2 wall minutes. When the keyed download API had no balance, one batch ran at 0.56 audio minutes per wall minute.

Total time is therefore download retries plus transcription, and transcription alone is the floor. Use speech-to-text last, cap the audio minutes per batch, and prefer short videos first.

## Practical rules

1. Try captions first, through a hosted service when the cloud IP is blocked.
2. Do not cache a cloud block as a missing caption or a failed video.
3. Use a paid or keyed transcript API for caption-less videos only within its budget.
4. Use audio plus whisper as the last option, and measure it in audio minutes, not video count.
5. Keep API keys out of proxied requests. See [[free-proxy-pools]].

Links: [docs/youtube-extraction.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-extraction.md), [docs/youtube-download-sources.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-download-sources.md), [src/youtube/ytdlp.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/ytdlp.py), [src/youtube/whisper.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/whisper.py), [yt-dlp PO Token Guide](https://github.com/yt-dlp/yt-dlp/wiki/PO-Token-Guide).
