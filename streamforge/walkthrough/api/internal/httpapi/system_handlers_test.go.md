# `api/internal/httpapi/system_handlers_test.go`

## What this file is for (plain English first)
Opens the lobby board on an empty studio, then on a studio with one
finished film, one waiting and one editor, and checks every number and
that no private name appears.

## Block by block
- `TestSystemPage`:
  - Empty platform: 60 minute rows, nothing due, no workers, speed `null`,
    CDN `null` with a note, `Cache-Control: public, max-age=0` (the test
    server's cache age is 0).
  - Two ready 61 s videos; one succeeded job with 30.5 s of work (waited
    2 s), one pending job; worker w1 with 2 slots.
  - Expects due 1, 1 active worker, 2 slots, 1 succeeded in the last hour
    and in 24 h, 61 video seconds, and **30 s per video minute** (30.5 s
    for 61 s).
  - The raw body must not contain either video id or `w1`.
- `TestRequestMetricsUseRoutePatterns`: two different video ids, an
  unknown `/api/...` path, an unknown top-level path and `/healthz`. The
  counter has exactly four series: `/api/videos/{videoID}` 404 x2,
  `/api/*` 404, `unmatched` 404, `/healthz` 200.

## What would break if removed
A raw-path label (one series per video) or a leaked id could slip in
unnoticed.
