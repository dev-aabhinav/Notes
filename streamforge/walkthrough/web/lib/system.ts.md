# `web/lib/system.ts`

## What this file is for (plain English first)
The **wording on the lobby board**: how a minute, a number of seconds and
the processing speed are written for people. Pure functions, so they are
tested without a browser.

## Concepts introduced here
- **Show "no data" as no data**: `processingSpeed(null)` says "No videos
  processed in the last 24 hours", not "0 s".
- **A human comparison**: 21 s per minute of video becomes "About 2.8x
  faster than real time" (60 / 21).
- **UTC labels**: `minuteLabel` uses `getUTCHours`, matching the chart
  title "(UTC)" and the server's minute buckets, whatever the visitor's
  time zone.
- **Polling floor**: `pollInterval` follows the server's `refreshMs` but
  never polls faster than 5 s.

## Block by block
- `minuteLabel(iso)` "14:05"; `formatSeconds(s)` "0.4 s" / "12 s" /
  "3 min 20 s" (and "–" for a negative or NaN value); `processingSpeed`;
  `pollInterval`.

## Tests
`system.test.ts`.

## What would break if removed
The system page would not compile.
