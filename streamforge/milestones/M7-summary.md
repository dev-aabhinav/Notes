# M7 summary: views, analytics and trending

## What was built and why
In film-studio terms: every cinema now has an **usher with a stopwatch**.
When a viewer's film starts, the usher fetches a **ticket** (watch
session) from the front desk. Every 10 s the usher reports how long the
film really played and which parts were reached. The desk keeps running
tallies on a **whiteboard** (Redis), and the bookkeeper copies them into
the **ledger** (Postgres) every 10 s. Directors get a **box-office office**:
totals, views per day, and how far into each film people stay. The lobby
gets a **"hot this week"** noticeboard (Trending).

Built:
1. **Watch sessions and heartbeats** (`api/internal/views`): one atomic Lua
   script per heartbeat checks the session belongs to this viewer and
   video, credits at most the real time since the last heartbeat (+2 s,
   max 60 s), records retention parts once per session, and counts a view
   at 30 s (or half a short video), once per viewer per video per 24 h and
   at most 20 per IP per video per day.
2. **Batched flush** (`flush.go`): `SPOP` up to 500 dirty video-days,
   read-and-delete their tallies in one `MULTI`, write them in one
   Postgres transaction (`views_daily`, `videos` totals, `video_retention`),
   put them back if Postgres fails. Every API instance runs one, plus a
   final flush on shutdown.
3. **Store** (`pkg/store/analytics.go`, migration 00006): batch upserts
   with `unnest`, trending with a 2-day half-life over 7 days, a zero-filled
   daily series, per-video stats, retention.
4. **API**: `POST /api/videos/{id}/watch-sessions`, `.../heartbeats`,
   `GET /api/videos/trending`, `GET /api/me/analytics?days=7|28|90`,
   `GET /api/videos/{id}/analytics` (owner only). Anonymous viewers get an
   `sf_viewer` HttpOnly cookie. Redis down → 503 `views_unavailable`;
   playback never depends on counting.
5. **Browser**: `PlayClock` (pure stopwatch) and `useViewTracking`
   (session on first play, heartbeats, `keepalive` on leaving, give-back on
   failure). Home page Latest/Trending tabs; `/studio/analytics`; analytics
   on each video's studio page; two SVG charts with tooltips, table view
   and validated light/dark colours.
6. **Browser e2e** `web/e2e/views-analytics.mjs`: 17 checks with two
   separate test viewers.

```mermaid
flowchart LR
  P[Player + useViewTracking] -->|start, heartbeats| A[API]
  A -->|Lua: credit, dedup, tallies| R[(Redis whiteboard)]
  F[Flusher every 10 s] -->|SPOP + MULTI| R
  F -->|one transaction| PG[(Postgres ledger)]
  PG --> T[Trending]
  PG --> D[Creator dashboard]
  PG --> W[Watch page count]
```

## Problems hit and how they were solved
1. **Trusting the client's watch time.** A heartbeat saying "I watched 10
   minutes" is just a number. Solution: the server only credits real time
   since the session's last heartbeat (plus 2 s slack for network jitter),
   capped at 60 s. A script can still watch, but only as fast as a human.
2. **Race between two heartbeats** from the same session (two tabs, a
   retry): with separate Redis commands both could read "not counted yet"
   and both count. Solution: the whole check-and-update is one Lua script,
   which Redis runs atomically. `TestConcurrentHeartbeatsCountOneView`
   fires 20 at once and gets exactly one view.
3. **The crash window** between taking counts out of Redis and the
   Postgres commit. Making this exactly-once needs a two-phase design
   (move to a "processing" key, idempotent batch ids). We accepted losing
   at most one 10 s batch on a hard crash; ordinary DB errors put counts
   back. Written down in ADR 0027.
4. **Two types for the same thing.** The first version had `views.Delta`
   and `store.ViewDelta` plus an adapter in `main.go`. Replaced with a
   type alias (`type Delta = store.ViewDelta`), so `*store.Store` is the
   flusher's sink directly; the tests compare days with a helper.
5. **A video deleted before its counts are flushed** would make the
   insert hit the foreign key and fail the whole batch, forever. The
   insert joins `videos`, so its rows are just dropped (tested).
6. **A video in a batch twice** (two days around midnight): `UPDATE ...
   FROM` applies only one matching row. The totals are summed per video
   first (tested in `TestApplyViewsAddsUp`).
7. **Small slips found by the compiler and tests**: `sprintf` instead of
   `fmt.Sprintf`; a duplicated comment; an import in `format.test.ts`
   broken by a scripted edit.
8. **E2E setup**: the signup selectors were wrong (labels are "Channel
   handle" and "Password", the button "Sign up"), and `api make-admin`
   exited 1 because `.env` wasn't loaded in that shell. Both fixed; the
   script header says how to run it.
9. **A full-page screenshot showed the sticky header mid-page** (a known
   Playwright artifact); the video analytics screenshot was cropped
   instead.

## Verified results (run in this milestone)
- Go: `go test -race -count=1 ./...` all pass (13 view-counter tests on
  real Redis with a fake clock, 3 store tests, 3 HTTP tests); golangci-lint
  0 issues; gofmt clean; migration 00006 applied.
- Web: 45 unit tests pass (incl. PlayClock 4, chart scale 6); lint,
  typecheck and production build clean.
- Browser e2e, 3 runs, 17/17 each (`bench/results/2026-12-10-m7-views-analytics.md`,
  test views on a local database, 20 s clip so a view needs 10 s):
  - view counted at 10.0 / 10.1 / 10.1 s of playback;
  - on the watch page 1.6 / 6.7 / 6.2 s later (0–10 s by design);
  - a rewatch by the same viewer not counted in any run;
  - dashboard: 2 views, 36 s watch time, retention from 3 sessions;
  - no console errors, no sideways scroll on an iPhone 13.
- Chart colours #257de0 (light) and #338ced (dark) passed the palette
  validator, including against the dark background #0a0a0a.
- Machine: 4 vCPU, Postgres 17.12, Redis 7.4.12, FFmpeg 6.1.1.
- **Not measured yet**: heartbeat throughput per instance, Redis vs direct
  Postgres counting under load (M9).

## Key decisions and trade-offs
| Decision | Chosen | Alternative | Why |
|---|---|---|---|
| What is a view | 30 s or half the video, credited server-side | Count on page load | Page loads are cheap to fake and count bounces |
| Where to count | Redis, flushed every 10 s | `UPDATE videos SET views = views+1` per view | One hot video would serialise on one row lock; batching = one write per video per 10 s |
| Atomicity | One Lua script per heartbeat | WATCH/MULTI or several commands | No race, one round trip, no retries |
| Dedup window | 24 h per viewer per video | Forever / none | Rewatching tomorrow is a real view; refresh-spamming today isn't |
| Anonymous identity | Random HttpOnly cookie + per-IP cap | Fingerprinting | Fingerprinting is invasive; cookie + cap is honest about its limits |
| IP storage | sha256(daily salt, ip), expiring | Raw IP | Enough to cap abuse for a day; can't track people across days |
| Flush guarantee | At most one batch lost on a hard crash | Exactly-once with idempotent batches | Much simpler; a few seconds of views is an acceptable loss |
| Trending | Decayed views, 7 days, half-life 2 days | All-time views / raw last-24 h | Recent beats big-but-old; no cliff at 24 h |
| Live updates on dashboard | Data as of the last flush, said on the page | Real-time from Redis | One source of truth; 10 s is fresh enough |
| Charts | Hand-drawn SVG | A chart library | Two simple charts; full control of accessibility and size |

## How to run it
```bash
docker compose -f deploy/docker-compose.yml --env-file .env up -d
set -a; . ./.env; set +a
go run ./api migrate && go run ./api   # and the worker, as in M4
cd web && npm run build && npm start
```
Watch a video for 30 s (or half of a short one); the count appears within
~10 s. Your numbers: `/studio/analytics`. E2E:
`node web/e2e/views-analytics.mjs <clip.mp4> <api binary> [screens dir]`.

## 10 interview questions (with model answers)
1. **How do you count views so they can't be trivially inflated?**
   The server decides. The client opens a session and reports watch time;
   the server credits at most real elapsed time (+2 s, ≤ 60 s) per
   heartbeat, counts a view only after 30 s, once per viewer per video per
   day, and at most 20 per IP per video per day. Sessions are bound to the
   viewer, so stealing a session id doesn't help. It is not bot-proof: a
   farm of real browsers on many IPs still works, which is what fraud
   detection on the stored data would be for.

2. **Why Redis and not just Postgres?**
   A popular video gets many heartbeats a second; `UPDATE ... SET views =
   views + 1` on one row serialises them on its lock and writes WAL for
   each. Redis does these increments in memory; the flusher writes one row
   per video per 10 s. Postgres stays the source of truth for what users
   see.

3. **What happens if Redis goes down?**
   Starting sessions and heartbeats return 503 and the player ignores it,
   so playback is unaffected; views during the outage aren't counted.
   Counts not yet flushed are lost if Redis loses its data. Counting is a
   best-effort feature; playback is not.

4. **What if the API crashes mid-flush?**
   If it crashes after `SPOP`/delete and before the commit, that batch
   (≤ 10 s of views for ≤ 500 video-days) is lost. If Postgres returns an
   error, the counts are added back with `HINCRBY`. Exactly-once would need
   a processing key and idempotent batch ids; not worth it for view counts.

5. **Why a Lua script?**
   The heartbeat reads the session, checks the binding, computes credit,
   updates totals, maybe sets the dedup key, checks the IP cap and records
   buckets. Separately, two concurrent heartbeats could both decide "count
   now". Lua runs atomically in Redis, in one round trip.

6. **How does several API instances flushing not double count?**
   `SPOP` removes members from the dirty set atomically, so each video-day
   goes to one flusher; that flusher then takes and deletes its hash in
   one `MULTI`. New heartbeats meanwhile create a fresh hash and re-add
   the member.

7. **How is trending computed?**
   Sum over the last 7 days of `views × 0.5^(age/2 days)` from
   `views_daily`, ready videos only, top 24. 100 views today beats 150 four
   days ago (100 vs 37.5). Not padded: if nothing was watched it's empty.

8. **How do you handle time zones?**
   Everything is filed and queried by UTC day, in Redis keys and in SQL
   (`(now() AT TIME ZONE 'UTC')::date`), and the charts format dates in UTC
   and say "(UTC)" in their titles. A view at 23:59:59 UTC goes into that
   day even if flushed after midnight.

9. **How does the browser make sure the last seconds are reported?**
   On pause/seek/buffering/end it sends at once; on tab hidden and
   `pagehide` it sends with `fetch(..., {keepalive: true})`, which outlives
   the page. Failed sends give the time back to the stopwatch to go with
   the next heartbeat.

10. **What's private about this?**
    Logged-out viewers get a random cookie that means nothing alone. IPs
    are only stored as a hash with a salt that changes daily and expires
    after 48 h, used only for the per-day cap. Analytics endpoints show a
    video's numbers only to its owner (404 otherwise).

## 5 teach-back questions for you (answer in chat)
1. A viewer watches 25 s of a 40 s video, closes the tab, comes back an
   hour later and watches 25 s more. How many views, and why?
2. Someone sends a heartbeat claiming 60,000 ms, 3 s after the last one.
   What does the server credit, and which rule decides it?
3. Walk through what happens to one view from the moment the server
   counts it until the number changes on the watch page.
4. Why might a creator's dashboard briefly show fewer views than they
   expect, and why is that acceptable here?
5. Explain the retention chart to a creator: what does "40% at the middle"
   mean, and why can a later point be higher than an earlier one in the
   raw counts?
