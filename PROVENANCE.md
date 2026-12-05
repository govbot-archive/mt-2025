# Provenance: Montana 2025 Regular Session

This repo is the archive of one finished legislative session: **Montana 2025 Regular Session**
(OpenStates session id `2025`, 2025-01-06 to 2025-05-03). It holds only that session's folder:

    country:us/state:mt/sessions/2025/

| | |
|---|---|
| Bills | 4,495 |
| Files | 94,044 |
| Bills with roll-call votes | 1,726 |
| OpenStates' count when copied | 6,159 (API 2026-11-28) |
| Copied from | [`govbot-history/mt-legislation-data`](https://github.com/govbot-history/mt-legislation-data) (until 2026-11-27: `govbot-data/mt-legislation`) |
| Source commit | [`fc9df35a00bce18a3dfd60a3e4218a598b1f3dfe`](https://github.com/govbot-history/mt-legislation-data/tree/fc9df35a00bce18a3dfd60a3e4218a598b1f3dfe) (2026-11-25T17:57:22-06:00) |
| Copied on | 2026-12-05 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/mt-legislation-scraper`](https://github.com/govbot-history/mt-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/mt-legislation-data.git src
    git -C src checkout fc9df35a00bce18a3dfd60a3e4218a598b1f3dfe
    diff -r src/country:us/state:mt/sessions/2025 country:us/state:mt/sessions/2025   # no output: identical

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
