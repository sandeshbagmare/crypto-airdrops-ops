# Fetch report 2026-12-26

| Source | Records | Status | Error |
|---|---|---|---|
| airdroplet | 16 | ok | - |
| airdropvillage | 0 | EMPTY - suspect | returned no rows |
| 99airdrops | 217 | ok | - |
| airdropstop | 0 | EMPTY - suspect | returned no rows |
| airdrops.io | 0 | EMPTY - suspect | returned no rows |

- refreshed this run: **230**
- retained from previous runs (source unavailable): **357**
- failing sources: airdropvillage, airdropstop, airdrops.io

Retained rows keep their original `fetched` date and carry `stale_since`, so a blocked
source never silently deletes records.

