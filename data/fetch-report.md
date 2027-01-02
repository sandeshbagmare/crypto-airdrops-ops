# Fetch report 2027-01-02

| Source | Records | Status | Error |
|---|---|---|---|
| airdroplet | 16 | ok | - |
| airdropvillage | 0 | EMPTY - suspect | returned no rows |
| 99airdrops | 226 | ok | - |
| airdropstop | 0 | EMPTY - suspect | returned no rows |
| airdrops.io | 0 | EMPTY - suspect | returned no rows |

- refreshed this run: **239**
- retained from previous runs (source unavailable): **358**
- failing sources: airdropvillage, airdropstop, airdrops.io

Retained rows keep their original `fetched` date and carry `stale_since`, so a blocked
source never silently deletes records.

