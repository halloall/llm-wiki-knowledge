---
title: "Free proxy pools for honest crawling"
summary: "How to use free proxy lists safely: use tested lists, rotate on failure, cap retries, respect robots.txt, keep an honest bot user agent and never send logins through a proxy."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-extraction.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/constants.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/blog/http.py, tools/youtube-download-sources.md]
tags: [tools]
---

A free proxy pool can fetch public pages from a machine whose own IP is blocked, at no cost. It is slow and unreliable, and some proxies are hostile. These rules keep the crawl useful, honest and safe. See [[free-proxy-limits]] for what a 10% success rate means for a large queue, and [[yt-dlp-free-proxy]], [[monosans-proxy-list]] and [[proxifly-list]].

## 1. Use lists that are tested automatically

Prefer public lists whose owner re-checks proxies on a schedule and sorts them by speed, such as [[monosans-proxy-list]] (hourly check) and [[proxifly-list]]. Put raw scraped lists last.

- Read only the first N entries from each list (for example 120) because the lists are sorted fastest first.
- Probe each proxy with a short request to the target site. Keep HTTP 200 only. Use a short timeout (7 s) and a bounded parallel probe.
- Record a health entry per proxy and drop dead entries.

**Why it matters:** an untested list wastes most of the probe budget on dead proxies. In the project test, the hourly-tested list gave about 1 working download in 12 probes, while a raw list gave about 1 in 150. A clean refresh tested 650 proxies and kept 13.

## 2. Rotate on failure

- Try the surviving proxies one by one, up to a fixed limit (for example 8 tries per video).
- Drop a proxy on timeout, connection error or a TLS error such as a self-signed certificate. A proxy that rewrites TLS is intercepting traffic.
- Bench a proxy that failed a download for a fixed time (for example 1 hour). Remove it after 3 consecutive failures or when it has not been checked for more than 7 days.
- Refresh the pool when it is stale (for example after 4 hours) and keep a bounded pool size (for example 200 entries).

**Why it matters:** a failed proxy should not stop the run. Rotation and a bounded pool let the job keep going and stop it from retrying the same broken address.

## 3. Cap retries

- Cap the number of proxies tried per item, and cap the inner downloader retries (for example 0 extractor retries, 3 download retries, 2 fragment retries).
- Give each proxy an outer timeout (for example 180 s). Stop the run cleanly when no fresh proxy is usable and leave the item queued for a later run.
- Use exponential backoff on HTTP 429 and stop after a bounded number of attempts.

**Why it matters:** free proxies are slow. Without caps, one item can block a whole batch and the job turns into a retry loop. A planned stop that leaves work queued is better than a hang or a ban.

## 4. Respect robots.txt

- Read `robots.txt` for the host and check whether your user agent may fetch the URL. If it is disallowed, do not fetch it, and do not retry in a loop or try to find a bypass.
- Keep a spacing between requests to the same host (for example 1 request per second) and a cache to avoid repeat fetches.
- Know the site rules. YouTube's `robots.txt` disallows paths such as `/results`, `/feeds/videos.xml` and `/youtubei/`; discovery uses plain pages and RSS with spacing.

**Why it matters:** skipped rules can get the crawler blocked or the project accused of abuse. A disallowed path stays off-limits even when another route exists.

## 5. Keep an honest bot user agent

Use a clear bot string with a project name and link, such as `youtube-credibility-bot/1.0 (+repo)`. Do not spoof a desktop browser.

**Why it matters:** site owners can see who is calling and contact the project. An honest agent also performed better in the project test: 3 of 60 probes reached the site with the honest agent, against 1 of 60 with a spoofed browser string. No login, paywall bypass or browser spoofing is used.

## 6. Never use free proxies for logins

A free proxy can read and change all traffic that passes through it.

- Use proxies only to fetch public pages, public video or public data.
- Never send a password, session cookie, API key or payment data through a free proxy.
- Do not send a keyed API request through the pool; call that API directly.
- Verify every downloaded file before use: size, file header and duration close to the catalog value.

**Why it matters:** a proxy operator can record or steal anything sent through it. Public pages cost nothing if intercepted; credentials and keys do not come back.

## Put together

The project's pool reads tested lists, probes a bounded prefix, keeps a health record per proxy, rotates on failure, caps tries per item, and sends only public requests. See [[youtube-download-sources]] for the measured yields and the exact constants.

Links: [docs/youtube-extraction.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-extraction.md), [src/youtube/constants.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/constants.py), [src/blog/http.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/blog/http.py).
