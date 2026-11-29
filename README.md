# South Dakota legislature: 2026 Regular Session (2026)

**A finished legislative session, archived.** 2026-01-14 to 2026-03-31.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, copied unchanged out of Govbot's older repos, when Govbot moved to one repo per session
(Nov 2026). Nothing here is scraped again. Corrections are made as visible commits until the repo
is locked read-only.

| | |
|---|---|
| This session's data | this repo |
| Its full git history | [govbot-history/sd-legislation-data](https://github.com/govbot-history/sd-legislation-data) |
| The raw scrapes it was built from | [govbot-history/sd-legislation-scraper](https://github.com/govbot-history/sd-legislation-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Every jurisdiction and repo | [catalog.json](https://chihacknight.github.io/govbot/catalog.json) · [llms.txt](https://chihacknight.github.io/govbot/llms.txt) |
| Where this copy came from | [PROVENANCE.md](PROVENANCE.md) |

## Layout
`country:us/state:sd/sessions/2026/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is the date of the first scrape that had it.
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Known gaps
- Govbot's scrapes from December 2025 to June 2026 held this session's bills without their actions; the actions arrived with the July 2026 scrape, so every action's `first_seen` is July 2026 or later.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
