---
title: "Free proxy limits for a large download queue"
summary: "A 10% success rate on free proxies means a large download queue drains very slowly; choose a paid balance, wait for free quota, or accept a slow drain."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-extraction.md, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-download-sources.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/constants.py]
tags: [tools]
---

Free proxies work, but they are slow and most tries fail. Plan the queue around that limit instead of hoping it will speed up. See [[free-proxy-pools]] for safe use and [[transcript-sources]] for the route order.

## What 10% means

A 10% success rate means about one try in ten gets audio. Nine tries fail on timeouts, blocks or dead proxies. Each failed try costs time, and the run needs several tries for one video.

For a large queue, this is the problem: the queue drains much more slowly than the number of queued videos suggests. Do not start a big batch assuming free proxies will clear it.

## Measured numbers

- **3 transcripts in 44 minutes.** That was the real output of one free-proxy audio and speech-to-text batch.
- **44 usable proxies out of 2,537 tested.** A full proxy-list refresh finds only a small set that can reach the target at all.
- **10% success rate** on proxy download attempts.

The usable set changes between runs. A pool that worked yesterday can be empty today. See [[youtube-caption-access]] and [[faster-whisper]].

## Honest options

1. **Add paid balance.** A keyed route is faster and more reliable when the account has balance. Keep the key out of proxied requests. See [[apify-transcripts]] and [[free-proxy-pools]].
2. **Wait for the free quota.** Use free daily or monthly allowance when it resets, and keep the keyed route for the most valuable gaps.
3. **Accept a slow drain.** Run the free pool in small batches. Stop cleanly when no usable proxy is left, keep the rest of the queue for a later run, and do not retry a dead proxy forever.

## Do not do this

- Do not raise retries to force a big batch through. That burns time and may get proxies or the project blocked.
- Do not mark the queue failed when the proxy pool is the problem. Keep the row queued. See [[blocked-for-missing-number]] for the same principle.
- Do not treat a missing download as proof that a video has no audio.

## Rule

Pick one option and say which one you picked. Use paid balance for a deadline, wait for free quota when time is not tight, and use the slow drain only when you accept the wall time.

Links: [docs/youtube-extraction.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-extraction.md), [docs/youtube-download-sources.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-download-sources.md), [src/youtube/constants.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/constants.py).
