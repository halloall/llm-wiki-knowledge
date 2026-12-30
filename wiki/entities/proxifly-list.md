---
title: "proxifly free proxy list"
summary: "A free proxy list for HTTP proxies on jsDelivr, updated every 5 minutes."
sources: [tools/youtube-download-sources.md, trading/buffy-notes.md]
tags: [tools]
---

**What it is for:** a free list of public HTTP proxies from `github.com/proxifly/free-proxy-list`. It is updated every 5 minutes and served through jsDelivr.

**What it costs:** free.

**How our code uses it:** third in the probe order, after [[monosans-proxy-list]] HTTP and SOCKS5, and ahead of proxyscrape. The code reads the HTTP list at the jsDelivr path and probes only the first N entries, since lists are sorted fastest first. Use self-testing lists like this ahead of raw scraped lists.

**Safety rule:** free proxies can read and change all traffic through them. Use them only to fetch public pages or public video. Never send a password, key, cookie or payment through a free proxy.

See [[free-proxy-pools]] for the pool rules, [[yt-dlp-free-proxy]] and [[youtube-download-sources]].
