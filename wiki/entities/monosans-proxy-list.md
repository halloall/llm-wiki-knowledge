---
title: "monosans proxy list"
summary: "A free proxy list of HTTP and SOCKS proxies that re-checks itself hourly and sorts by speed."
sources: [tools/youtube-download-sources.md, trading/buffy-notes.md]
tags: [tools]
---

**What it is for:** a free list of public HTTP and SOCKS proxies from `github.com/monosans/proxy-list`. It re-checks proxies hourly and sorts them by speed, so it is a better first choice than raw scraped lists.

**What it costs:** free.

**How our code uses it:** first in the probe order, then [[proxifly-list]], then proxyscrape last. The list is read as bare `ip:port` lines. Proxies are tested with a short YouTube watch-page GET before use.

**Yield:** about 1 working proxy in 12 probes for [[yt-dlp-free-proxy]] from the cloud IP on 2026-12-29, against about 1 in 150 for raw proxyscrape. A full proxy round still usually downloads 0 or 1 file.

**Safety rule:** free proxies can read and change all traffic through them. Use them only to fetch public pages or public video. Never send a password, key, cookie or payment through a free proxy.

See [[free-proxy-pools]] for the rules that make a free proxy pool safe and useful, and [[youtube-download-sources]].
