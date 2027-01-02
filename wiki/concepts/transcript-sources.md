---
title: "Transcript sources and fallback order"
summary: "Try captions first, then a free download route, then speech-to-text last; check caption quality, record the route for every row, and inspect before marking a caption missing."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-extraction.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/quality.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/constants.py, https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-download-sources.md, chat-notes-forward-scoring-and-transcript-quality.md]
tags: [tools]
---

Do not jump to audio when a video may already have a transcript. Use the cheapest, most accurate route first and save speech-to-text for last. See [[youtube-caption-access]] for why cloud IPs get `LOGIN_REQUIRED` and why audio plus speech-to-text is slow, and [[chinese-trading-text]] for how to read Chinese transcripts. See [[apify-transcripts]], [[faster-whisper]] and [[yt-dlp-free-proxy]].

## Fallback order

1. **Captions first.** Read manual captions, then auto captions, from the platform. Request exactly one language per video and use a fixed language priority (for example channel language, then English, Simplified Chinese, Traditional Chinese). Check whether captions exist before paying for another route; see [[apify-transcripts]].
2. **A free download route next.** When captions are off or missing, get the audio through a free route: direct tooling when the IP allows it, or yt-dlp through a free proxy pool. If a free-key API is available, use it only within its quota and keep the key out of proxied requests; see [[free-proxy-pools]].
3. **Speech-to-text last.** Transcribe the audio with [[faster-whisper]] on CPU. It costs wall time, not requests, so it is the last resort, not the default.

The project's caption-less order is: caption API, then an AI transcript API when budget allows, then the keyed audio download, then the free proxy pool audio, then whisper on whichever audio arrived. A row that gets no audio stays queued for a later run.

## Check caption quality

A stored transcript is not correct just because it has text. Compare the text and segments with the video duration.

| Flag | Rule |
| --- | --- |
| `empty` | Fewer than 50 characters |
| `too_short` | Below 40 characters per minute for CJK text, or 120 characters per 60 seconds for Latin text |
| `truncated` | Last segment ends more than 60 s before the video ends |
| `repetitive` | One sentence of 20 or more characters repeats at least 5 times and is at least 20% of the text |

Also clean the caption format before storing: remove markup and rolling auto-caption duplicates, and join split Latin acronyms in CJK text. Before speech-to-text, verify the audio file: it exists, is above 100 KB, starts with the expected file header (`ftyp`), and its duration is within max(30 s, 15%) of the catalog duration. A bad file rejects the source that delivered it.

## What to do with a flagged transcript

A quality flag marks a transcript for caution. It is not a reason to delete it.

- **Report only.** The check writes `data/youtube/quality_report.json` and `quality_report.md`, plus a side file `data/youtube/quality_flags.json` keyed by video id. It never edits or deletes a transcript, and it does not change the catalog. The claim extractor reads the side file.
- **Skip `empty`, down-weight the rest.** The claim extractor skips transcripts flagged `empty`. For `too_short` and `truncated` it lowers claim confidence by 0.2, with a floor of 0. A flagged transcript can still give a claim, at lower confidence.
- **Tune the rule against real speech.** The `repetitive` rule gave 73 false positives from normal fillers such as "Yeah." or "Look at that." until it needed a 20-character minimum, at least 5 repeats and at least 20% of the text. Re-check a new flag rule on stored transcripts before trusting its count.
- **A low flag count is a result.** On 2026-12-29, 6 of 637 stored transcripts were flagged (2 `too_short`, 4 `truncated`) and 0 were `empty` or `repetitive`. That says the stored transcripts are mostly sound.
- **Add a `--since` filter** so a weekly run checks only transcripts stored after a date and does not re-flag old history.

## Record the route for every row

Each catalog row must say where its transcript came from and what state it is in:

- `transcript_source`: `manual`, `auto` or `whisper`.
- `transcript_status`: `pending`, `ok`, `unavailable` or `failed`.
- `transcript_reason`: for example `no_captions`, `no_transcript_found`, `members_only`, `no_audio` or `generated_from_audio`.
- `route`: which pass picks the row up next (`captions`, `supadata`, `whisper`), or `null` when terminal.

Store the fetched time and keep a ledger for each paid or keyed source. Without the route, a later run cannot tell what was already tried and pays again, or retries a terminal row forever.

## Do not mark a missing caption as a failure until you inspect it

A missing caption is not the same as a failed fetch. Several different states look alike from the outside:

- **Captions turned off (`TranscriptsDisabled`):** the video is not a failure. It is a candidate for audio and speech-to-text, so keep it queued with `no_captions`.
- **Members-only or unavailable:** terminal `unavailable` with the exact reason. Do not retry and do not count it as failed.
- **Transient error:** an IP block, bot check or timeout says nothing about the video. Do not cache it as terminal; leave the row failed or pending for a later run.
- **No speech in the audio:** only after actual audio download and repeated transcription attempts that return no text, mark it terminal `unavailable/no_audio`.
- **Cloud IP block:** a bot check on the watch page is not proof that captions are missing. Report captions as unknown rather than guessing.

The rule is the same as for a blocked trading rule: name the exact reason and do not turn a guess into a result. See [[blocked-for-missing-number]] for that principle and [[youtube-download-sources]] for the tested routes.

Links: [docs/youtube-extraction.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-extraction.md), [src/youtube/quality.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/quality.py), [src/youtube/constants.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/constants.py), [docs/youtube-download-sources.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/youtube-download-sources.md).
