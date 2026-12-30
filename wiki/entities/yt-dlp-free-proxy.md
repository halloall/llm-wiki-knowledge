---
title: "yt-dlp through a free proxy"
summary: "Download public YouTube audio from a cloud machine with yt-dlp through a free HTTP proxy, with no key and no cost."
sources: [tools/youtube-download-sources.md, trading/buffy-notes.md]
tags: [tools]
---

**What it is for:** downloading public YouTube audio from a cloud IP, such as GitHub Actions, where direct yt-dlp is blocked by the bot check. It is the first audio option for caption-less videos, ahead of a paid key.

**What it costs:** free. The proxy pool comes from [[monosans-proxy-list]], [[proxifly-list]] and proxyscrape.

**How it works:**
- Probe proxies with a short YouTube watch-page request, keep the working ones, then try yt-dlp through them one by one.
- Example command: `yt-dlp --proxy http://host:port --js-runtimes node -f "bestaudio[ext=m4a]/bestaudio" <watch URL>`.
- A proxy that returns a self-signed certificate on googlevideo is intercepting TLS; drop it.
- Verify each file before speech to text: size above 100 KB, `ftyp` header, and duration close to the catalog duration.
- Then run [[faster-whisper]] on the audio.

**Yield:** low. The owner saw 150 proxies probed, 11 reach YouTube, and 1 download work. One 34-second captions-off video gave a verified 548,362-byte m4a and a Chinese transcript in about 49 seconds. Expect many rounds.

**Budget backup:** the loader.to / p.savenow.to API with a free key is the second option, behind a request switch that is off by default. The key is kept as a secret and is never printed.

**Safety rule:** free proxies can read and change all traffic through them. Use them only to fetch public pages or public video. Never send a password, key, cookie or payment through a free proxy. Our proxy pool sends only the public watch URL and public video requests.

See [[free-proxy-pools]] for the safe pool rules, [[transcript-sources]] for the transcript fallback order, and [[youtube-download-sources]].
