# Montana legislature: 2025 Regular Session (2025)

**A finished legislative session, archived.** 2025-01-06 to 2025-05-03.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, copied unchanged out of Govbot's older repos, when Govbot moved to one repo per session
(Nov 2026). Nothing here is scraped again. Corrections are made as visible commits until the repo
is locked read-only.

| | |
|---|---|
| This session's data | this repo |
| Its full git history | [govbot-history/mt-legislation-data](https://github.com/govbot-history/mt-legislation-data) |
| The raw scrapes it was built from | [govbot-history/mt-legislation-scraper](https://github.com/govbot-history/mt-legislation-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Every jurisdiction and repo | [catalog.json](https://chihacknight.github.io/govbot/catalog.json) · [llms.txt](https://chihacknight.github.io/govbot/llms.txt) |
| Where this copy came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- Actions before 2025-11-27 carry 2025-11-27 as `first_seen`, not the date they happened: that is when Govbot's record of this session starts.
- OpenStates lists 6,159 records for this session; this repo has 4,495. The difference is not missing legislation: OpenStates keeps an old record for a bill draft after it is introduced (1,662 such records), and two Senate numbers, SB 6 and SB 85, for drafts introduced instead as HB 117 and HB 161.

## Layout
`country:us/state:mt/sessions/2025/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is the date of the first scrape that had it.
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
