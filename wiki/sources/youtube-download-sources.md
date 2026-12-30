---
title: "YouTube download sources tested from a cloud IP (2026-12-29)"
summary: "A test report on web downloaders, keyless APIs, bots and proxies for fetching YouTube audio from a US cloud IP."
sources: [tools/youtube-download-sources.md]
tags: [tools]
---

**What it claims:** on 2026-12-29, from a US cloud IP, the only working routes for YouTube audio were [[yt-dlp-free-proxy]] and the loader.to / p.savenow.to API with a free key. No free keyless web downloader or keyless subtitle API worked.

**Evidence:** the report tested two videos (one 13 min Chinese with captions off, one 29:54 English with captions). It gives the exact request and result for each site, API and bot. Key findings:
- yt-dlp through a free HTTP proxy returned a valid 2.6 MB m4a in 4 seconds. The owner saw 150 proxies probed, 11 reach YouTube and 1 download work.
- The loader.to API with a free key returned an MP3 at once for the 13-minute video. The free key has 25 requests, then pay-as-you-go with crypto only. Per-request price for audio is $0.0002.
- Everything else was dead in the US, required JavaScript/Cloudflare, needed a paid plan, or needed a human with a Discord or Telegram account.
- The proxy pool uses [[monosans-proxy-list]], [[proxifly-list]] and proxyscrape. A 34-second captions-off video gave audio plus a [[faster-whisper]] transcript end to end.

**Limits:** one test day and one cloud IP (OVH datacenter, Hillsboro, Oregon). Only two test videos, and the 30-minute video was not requested with the paid key. Proxy yields are stochastic and vary by run.

**Pages it supports:** [[yt-dlp-free-proxy]], [[monosans-proxy-list]], [[proxifly-list]], [[faster-whisper]], [[apify-transcripts]], [[free-proxy-pools]], [[transcript-sources]] and [[youtube-caption-access]].
