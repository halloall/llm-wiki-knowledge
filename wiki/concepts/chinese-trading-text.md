---
title: "Chinese trading text for rule extraction"
summary: "Five traits of Chinese trading text that break simple keyword matching, and why a fixed, pattern-matched vocabulary beats machine translation for rule extraction."
sources: [https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/extractor.py, https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/complete_rules.py, https://github.com/halloall/youtube-trading-credibility/blob/main/config/asset_aliases.yaml, https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/supadata.py]
tags: [tools]
---

Chinese trading videos and posts are hard to scan with a keyword list. Five traits matter before you write the matcher. See [[keep-quotes-verbatim]] for how the original text is stored, and [[one-field-short-rules]] for what to do when a field is missing.

## 1. Simplified vs Traditional characters

The same word has different characters in the two scripts: `标普` / `標普`, `纳指` / `納指`, `比特币` / `比特幣`, `黄金` / `黃金`. A pattern written only in Simplified characters misses the Traditional form.

- The asset alias map lists **both scripts** for every Chinese asset name.
- Rule: match both scripts, and do not convert the stored text. Keep the script the speaker used.

## 2. ASR homophones

Auto captions and speech-to-text pick characters by sound, so a rule word can come back as a same-sound character or a different word. Latin acronyms can split into single letters (`M AC D`), and CJK text can gain spaces.

- The Supadata cleanup joins split acronyms in CJK text (`M AC D` -> `MACD`) and strips spaces between CJK characters.
- Do not silently rewrite the source text. Keep the original sentence, and add a known variant to the vocabulary only when you can point to the transcript.
- An ASR typo that changes an action word can move a sentence from testable to partly testable. Record it as a missing or unclear item; do not guess.

## 3. No word spaces

Chinese does not put spaces between words. Sentence splitting therefore uses punctuation, commas and character counts:

- Long clauses over 60 characters are cut at Chinese commas (`，`) or commas (`,`).
- Unpunctuated transcripts (spaces between spoken phrases) are grouped into ~45-character units.
- Chinese text with no spaces at all is cut into 50-character chunks.
- Content matching for Chinese uses **CJK bigrams**, not words.

Do not rely on whitespace tokenisation. A sentence split can fall inside a thought, which is one reason the quote keeps two sentences before and after the rule sentence.

## 4. Number words

Creators often say numbers as Chinese words or mixed forms. The extractor parses Arabic digits (`4`, `2,222`, `2.5`), Chinese forms (`一万`, `十万`, `两千二百二十二`), mixed forms (`1万`, `10万`), percentages (`百分之...`), multiples (`翻倍`, `10倍`, `x3`) and counts (`四次`, `出了4次`).

- A vague or non-standard run (`四五次`, or a year) is not turned into one number; the parser leaves it unguessed and keeps the raw snippet.
- Keep the raw matched text next to the parsed value so a reviewer can check it.

## 5. Fixed vocabulary by pattern beats machine translation

The rule extractor is deterministic: no model, no API key, no network. It matches a fixed English and Chinese vocabulary for actions (`买入`, `卖出`, `止损`, `止盈`), triggers, indicators, timeframes (`日线`, `4小时`), assets, filters and numbers.

Why this beats machine translation for this job:

1. **Traceable.** Each field comes from a specific matched pattern in the source sentence, so a reviewer can see why the claim was extracted.
2. **Repeatable.** The same text gives the same fields and the same `claim_id`; no model drift between runs.
3. **No silent rewriting.** Translation changes word order and can drop numbers or hedges. A fixed vocabulary keeps missing parts missing (`None`) instead of inventing them.
4. **Cheap and testable.** It runs offline on stored transcripts and has unit tests. A language-model pass is a later, optional step, off by default.

The trade-off is recall: a fixed vocabulary misses phrasings it has never seen. The answer is to add variants with evidence, not to switch the whole step to translation.

Links: [docs/claims.md](https://github.com/halloall/youtube-trading-credibility/blob/main/docs/claims.md), [src/claims/extractor.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/extractor.py), [src/claims/complete_rules.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/claims/complete_rules.py), [config/asset_aliases.yaml](https://github.com/halloall/youtube-trading-credibility/blob/main/config/asset_aliases.yaml), [src/youtube/supadata.py](https://github.com/halloall/youtube-trading-credibility/blob/main/src/youtube/supadata.py).
