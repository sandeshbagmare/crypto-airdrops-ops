# Fetch report 2026-12-11

| Source | Records | Status | Error |
|---|---|---|---|
| airdroplet | 16 | ok | - |
| airdropvillage | 0 | EMPTY - suspect | returned no rows |
| 99airdrops | 200 | ok | - |
| airdropstop | 383 | ok | - |
| airdrops.io | 0 | EMPTY - suspect | returned no rows |

- refreshed this run: **523**
- retained from previous runs (source unavailable): **59**
- failing sources: airdropvillage, airdrops.io

Retained rows keep their original `fetched` date and carry `stale_since`, so a blocked
source never silently deletes records.

