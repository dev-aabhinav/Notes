# `web/lib/system.test.ts`

## What this file is for (plain English first)
Five small checks of the lobby board's wording.

## Block by block
- UTC hour and minute, not local time.
- `formatSeconds` picks a unit by size.
- Processing compared with real time (faster and slower).
- `null` says nothing was processed instead of showing 0.
- Polling follows the server's cache but never faster than every 5 s.

## What would break if removed
Wording regressions (a 0 for "no data", a local-time label) would slip in.
