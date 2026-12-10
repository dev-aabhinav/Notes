# `api/internal/httpapi/system_handlers.go`

## What this file is for (plain English first)
Serves the **lobby board** to the public: `GET /api/system`. Reads the
cached snapshot and turns it into JSON with friendly names, and computes
"seconds of processing per minute of video".

## Concepts introduced here
- **Aggregates only on a public endpoint**: counts and averages, never ids,
  titles, worker names or error messages. The test checks that.
- **`*float64` for "no value"**: `processingSecondsPerVideoMinute` is
  `null` when nothing was processed. 0 would claim processing is instant.
- **Honest unknowns**: the CDN hit rate is `null` with a note until a real
  CDN exists (M11). The brief says "if available"; it is not, so we say so.
- **`Cache-Control: public, max-age=N`** with N = the server cache's age:
  a CDN in front may keep it exactly as long as the server would.
- **`refreshMs`**: the server tells the page how often polling is useful.

## Block by block
- Response types: `systemResponse`, `queueJSON`, `workersJSON`,
  `jobMinuteJSON`, `lastHourJSON` (`succeeded`, `dead`,
  `avgQueueWaitSeconds`), `last24hJSON`, `cdnJSON`.
- `handleSystem`: `s.system.Get`; on error `internalError` (500); copy
  the numbers; per-minute list; last-hour totals summed from the 60
  minutes; the ratio `processing / (video / 60)` only when video > 0; the
  cache header; `writeJSON`.

## Tests
`system_handlers_test.go`: `TestSystemPage`.

## What would break if removed
The `/system` page would show "Could not load the system status".
