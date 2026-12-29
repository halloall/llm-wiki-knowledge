# Purpose

This is just's knowledge wiki. It keeps what we learn while building and testing trading ideas, so the same lesson is never learned twice.

## What it is for

- Trading strategies that were tested, what happened, and why they worked or failed.
- Fundamentals that predict returns, and the evidence behind them.
- Ways of thinking: mental models, checklists, decision rules and mistakes to avoid.
- Useful tools: data sources, APIs, scripts, libraries, free services and how to use them safely.
- Lessons from running projects, such as data pitfalls, cost traps and method rules.

## Main questions it should answer

1. Which trading strategies have held up in a real test, and which have not?
2. What basic facts or habits help a trader or investor make better decisions?
3. Which tools and free services are worth using, and how do I use them without leaks or waste?
4. What have we learned from our own projects?

## Scope

- In: tested trading rules, market structure facts, fundamental signals, risk and sizing, thinking tools, software and data sources, project lessons.
- Out: API keys, passwords, account details, personal data, paid content copied in full, price predictions.

## Language and style

- Write pages in English. Keep the original Chinese words in brackets when a term is quoted from a Chinese source.
- Short pages. One subject per page. Say where each fact comes from.

## Repo and website

- The repo is public: https://github.com/halloall/llm-wiki-knowledge
- The website is on: https://halloall.github.io/llm-wiki-knowledge/
- Because the repo is public, never put a secret, key or private note in `raw/` or `wiki/`.

## Source folders

Put each new source in the folder for its field. Sources are never moved later, so choose now:

- `raw/trading/`: strategy videos, transcripts, backtest reports, rule cards.
- `raw/investing/`: fundamentals, factors, macro, company notes.
- `raw/thinking/`: mental models, decision making, psychology, checklists.
- `raw/tools/`: tools, data sources, APIs, libraries, how-to notes.

Tag every page with the name of its field: `trading`, `investing`, `thinking`, `tools`.

## Rules just gave

- Every strategy page must state its test status and the date: tested and holds, tested and fails, or not tested yet. Give the data, the timeframe, the fees and the sample size.
- A strategy that failed stays in the wiki, with why it failed. Failure is knowledge too.
- Nothing here is investment advice. Write it as what a source claims or what our test showed.
- Never store a key, token or password. Write where the key is kept instead.
- Prefer updating an existing page to making a near-duplicate. Link pages to each other.
