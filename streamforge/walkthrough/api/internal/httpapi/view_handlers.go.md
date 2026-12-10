# `api/internal/httpapi/view_handlers.go`

## What this file is for (plain English first)
The ticket desk: "I'm starting to watch" opens a ticket; "I watched another
ten seconds" is checked against it. It also works out **who** is watching:
the logged-in member, or an anonymous visitor recognised by a wristband
(the `sf_viewer` cookie).

## Concepts introduced here
- **Anonymous identity cookie**: random, means nothing alone, HttpOnly
  (scripts cannot read it), `SameSite=Lax`, path `/api/videos` (only sent
  where needed), one year.
- **Graceful degradation**: if Redis is down, answer 503
  `views_unavailable` (a warning in the log). Counting is a side feature;
  playback never depends on it.
- **Rate limit on the expensive step**: starting sessions is limited to 60
  a minute per IP (fixed-window limiter from M1). Heartbeats are cheap and
  bounded by the credit cap.
- **Input bounds**: `watchedMs` 0..600000 and ≤ 20 buckets; unknown JSON
  fields rejected (so `{"views": 100}` is a 400, not ignored).

## Block by block
- `viewerCookie = "sf_viewer"`.
- `viewerOf(w, r, create)`: session user → `u:<id>`; valid cookie →
  `a:<id>`; else create one (only when starting a session) or return "".
  The comment says plainly what cookies can and cannot stop.
- `watchSessionResponse{sessionId, heartbeatMs, thresholdMs}`.
- `handleStartWatch`: rate limit → video must be ready (same 404 as the
  watch endpoint for hidden or missing) → viewer → `views.Start` → 201.
- `heartbeatRequest`, `heartbeatResponse{creditedMs, counted}`.
- `handleHeartbeat`: decode and bound-check → viewer (no cookie → 404
  `no_session`) → `IPHash(clientIP)` → `views.Heartbeat` → 404 for
  `ErrNoSession` (expired or not yours; the player starts a new session),
  503 for Redis errors, 200 otherwise.
- `viewsUnavailable`.

## Tests (`view_handlers_test.go`)
See `view_handlers_test.go.md`.

## What would break if removed
No views would be counted; the player's requests would 404 (and be
ignored), so playback would still work.
