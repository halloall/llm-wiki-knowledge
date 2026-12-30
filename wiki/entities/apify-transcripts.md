---
title: "Apify YouTube transcripts"
summary: "An Apify actor that returns YouTube captions for about $0.00276 per transcript."
sources: [tools/youtube-download-sources.md, trading/buffy-notes.md]
tags: [tools]
---

**What it is for:** getting video transcripts from normal YouTube captions. The actor is `johnvc/YoutubeTranscripts`.

**What it costs:** $0.00276 per transcript. It reads normal captions only. Videos with captions turned off need audio plus [[faster-whisper]] or another paid API.

**Where it fits:** first step for captions. For caption-less videos the order is Apify captions, then a generate API, then [[yt-dlp-free-proxy]] audio plus whisper, then the keyed savenow API as backup. Any API key stays in project secrets and is never printed or put in this wiki.

See [[transcript-sources]] for the full fallback order and quality checks, and [[youtube-download-sources]].
