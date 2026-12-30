---
title: "faster-whisper"
summary: "A local speech-to-text tool that turns downloaded Chinese or other audio into text on CPU."
sources: [tools/youtube-download-sources.md, trading/buffy-notes.md]
tags: [tools]
---

**What it is for:** speech to text for caption-less videos. It runs on CPU and fits a GitHub Actions free worker.

**What it costs:** free and open source. It uses wall time, not download requests. GitHub Actions bills every job as at least one full minute.

**Config and results:**
- Model `small`, `int8`, CPU. Pin `av` below 19 for faster-whisper 1.2.
- A 34-second Chinese video transcript took about 16 seconds in the owner test.
- In the end-to-end proxy run, whisper `small` (`int8`, zh) produced 196 characters in 15 segments with `language: zh-Hans`.

**Order:** use [[apify-transcripts]] captions first; for caption-less videos use [[yt-dlp-free-proxy]] audio plus whisper, with the keyed API as backup. Speech-to-text is the last resort; see [[transcript-sources]] for the full order and quality checks, and [[youtube-caption-access]] for the block that forces this fallback and its cost in time. See [[youtube-download-sources]].
