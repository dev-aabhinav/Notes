# M6 summary: the product frontend and the live pipeline view

## What was built and why
In film-studio terms: the cinema now has a front of house. Visitors see
**listings** (home feed, newest first), each director has their own
**page** (channel), and the screening room (watch page) shows the film
with its title, real view count, director and "you might also like". The
director has an **office** (studio) with a production sheet of all their
films and, for each one, a **live board of the editing room**: delivered →
waiting for an editor → fetch → inspect → cut the copies (with %) →
posters → save to vault → publish → ready, each with how long it took.

Built:
1. **Listings API**: `GET /api/videos` (feed), paged channel pages, and
   `GET /api/videos/{id}/related`, all with **keyset pagination** and an
   opaque cursor (24 per page; limit+1 to detect a next page). Migration
   00005 adds the index for channel pages.
2. **Studio API** (login required, owner only, 404 otherwise):
   `GET /api/me/videos`, `GET /api/videos/{id}/pipeline` (video, upload,
   job with attempt/maxAttempts/startedAt/retryAt/progress, and
   `serverTime`), `PATCH /api/videos/{id}` (title and description).
3. **A real step timeline from the worker**: a `tracker` records each
   step's start and end; the runner saves new progress about once a second
   (`ProgressInterval`) and once more before the job finishes, so the final
   timings survive. `jobs.started_at` (migration 00004) is set on the
   database clock at every claim, which also clears old progress.
4. **Owner-facing failure reasons**: a dead job writes
   `videos.failure_reason`, the error's own words for a bad file and a
   generic sentence otherwise. The raw `last_error` never leaves the
   server.
5. **Frontend**: site header with login state (session context), home
   feed, channel page, watch page with related videos, studio with your
   videos and the live pipeline view, a studio page per video with the
   details form, a 404 page; skeletons, empty and error states everywhere;
   1 → 2 → 3 → 4 column responsive grid.
6. **Browser e2e** `web/e2e/product-tour.mjs`: 23 checks from signup to an
   iPhone-sized layout.

```mermaid
flowchart LR
    W[Worker: tracker] -->|~1 s, fenced| J[(jobs.progress<br/>started_at)]
    J --> A[GET /pipeline<br/>owner only]
    A -->|poll 2 s| S[Studio PipelineView]
    V[(videos ready)] --> F[GET /videos?cursor]
    F --> H[Home feed / channel / related]
```

Why this way: the pipeline view needs real timings, so they had to come
from the worker, not be guessed in the browser. Polling every 2 s (rather
than SSE/WebSockets) is the simplest thing that is as fresh as the data,
because the worker saves about once a second anyway (ADR 0026).

## Problems hit and how they were solved
1. **Progress was too coarse.** Progress was only saved with the heartbeat
   (every 15 s), but a 20 s clip finishes in ~9 s: the live view would have
   jumped from "queued" to "ready". Added `ProgressInterval` (1 s, only when
   there is news) and a final save before Complete/Fail.
2. **A real M2 bug found by the e2e tour**: an intermittent
   `net::ERR_FILE_NOT_FOUND` for a `blob:` URL in the console.
   `readDuration` revoked the blob URL while the hidden `<video>` was still
   reading the file. Fixed by stopping the element (remove `src`, `load()`)
   before revoking. Three clean runs after.
3. **React lint `set-state-in-effect`** flagged calling `refresh()` (which
   sets state) directly in the session effect. Restructured: a pure
   `loadMe()` and state set only in the promise callback. The same idea
   shaped `useApi` (results keyed by path instead of resetting state).
4. **Test harness surprises**: a cursor `%%%` returned 200 because Go drops
   an invalid query parameter (used `!!!` instead); Postgres could not infer
   a parameter's type used twice in one insert (`$1::uuid`, `$1::text`);
   the e2e checked the empty state before the list loaded (now waits); the
   expected 401 from `/api/me` when logged out is allowed in the console
   check; the phone screenshot was black because the player chunk had not
   loaded (now waits for it).
5. **Phone header wrapped onto two lines.** Hid the "Home" link below the
   `sm` breakpoint (the logo goes home). iPhone 13: one line (57 px).
   iPhone SE (320 px) still wraps (89 px) but nothing scrolls sideways:
   accepted.
6. **Docker had stopped mid-milestone** (connection refused from Postgres);
   restarted dockerd and Compose.

## Verified results (run in this milestone)
- `go test -race -count=1 ./...`: all packages ok. golangci-lint: 0 issues.
- Web: 34 unit tests pass (5 files), lint and typecheck clean, production
  build ok.
- CI on the push (run 48580962916): go and web jobs green.
- E2E product tour (recorded run, 4 vCPU Xeon @ 2.30 GHz, 15 GiB, FFmpeg
  6.1.1, one worker, local stack): **23 of 23 checks passed**. For a
  generated 20 s 720p clip the studio showed: upload 54 ms, waiting for a
  worker 1.8 s, fetch 12 ms, probe 60 ms, encode (240p/360p/480p/720p in one
  pass) 6.0 s, poster+sprite 816 ms, save 47 ms, publish 4 ms; **upload
  finished to ready 8.8 s** (7.0-9.3 s over 9 runs that day). Encode % seen
  live: 22, 57, 95. Saved in streamforge
  `bench/results/2026-12-10-m6-product-tour.md` with raw logs and
  screenshots.
- Not measured yet: anything with real users or real network (R2, CDN):
  M9 and M11.

## Key decisions and trade-offs
| Decision | Chosen | Alternative | Why / cost |
|---|---|---|---|
| Paging | Keyset with opaque cursor | OFFSET/page numbers | No gaps/repeats, constant cost; cannot jump to "page 7" |
| Cursor contents | base64url "time\|id", unsigned | Signed/encrypted token | Nothing secret inside; forging one only asks a public question |
| Live updates | Polling 2 s (10 s hidden), stop when terminal | SSE / WebSocket | Simplest, proxy/CDN friendly, as fresh as the 1 s saves; costs a request per 2 s per open studio |
| Progress saves | ≤ 1/s when changed + final save | Only with heartbeat (15 s) | Live view possible; one small UPDATE/s per running job |
| Step times | Worker clock inside progress; queue times on DB clock | Mix them | Never subtract across clocks |
| Error shown to owner | `failure_reason` (own words for bad file, generic otherwise) | Show `last_error` | No internal paths/tool output leak; operators still see the detail |
| Data fetching | Client-side hooks | Server components with fetch | Simple with cookie sessions via `/api` rewrite; no SEO-ready HTML (fine for a demo) |
| Posters | Plain `<img>` from CDN | `next/image` | Already sized; avoids image proxying cost |
| Related videos | Same channel first, then latest | Recommender | Honest placeholder; no watch data yet |
| Trending | Deferred to M7 | Fake it | Needs real views; no fake numbers |
| Studio list | 100 max, no paging | Paging | Demo quotas are tiny |

## How to run it
```bash
make up && make migrate     # applies 00004 and 00005
go run ./api serve          # with .env loaded
go run ./worker run
cd web && npm run build && npx next start   # or npm run dev
```
Open http://localhost:3000: sign up, make yourself admin (`api make-admin
you@example.com`) or redeem an invite, drop a video on /studio and watch
the pipeline. Ready videos appear on the home feed and on `/c/<handle>`.
E2E: `node web/e2e/product-tour.mjs tour.mp4 <api-binary> [shots-dir]`.

## 10 interview questions (with model answers)
1. **Why keyset pagination instead of OFFSET?**
   OFFSET reads and discards every skipped row, so deep pages get slower,
   and inserts between requests shift rows, so users see duplicates or miss
   items. Keyset says "after this (published_at, id)", which an index
   answers directly and new rows cannot shift. The cost: no random access
   to page N, which a feed with "Load more" does not need.

2. **Why is `id` in the cursor and the ORDER BY?**
   `published_at` is not unique. Without a tie-breaker, rows with the same
   timestamp have no defined order, and a cursor at a tie can skip some.
   `(published_at, id)` is unique, so the order is total. The store test
   creates three videos with identical times to prove it.

3. **How do you know there is a next page without COUNT?**
   Ask for limit+1 rows. If you get limit+1, there is more: drop the extra
   and build the cursor from the last kept row.

4. **Is the cursor a security risk?**
   It is base64, not encryption: anyone can read or forge one. It only
   contains a publish time and a public id, and a forged cursor can only ask
   "ready videos older than X", which anyone may ask. It is validated (UUID
   regex, time parse) before use, and all SQL is parameterised; a bad
   cursor is a 400, never a 500.

5. **How does the live pipeline view work end to end?**
   The worker's tracker records step start/end times and encode percent;
   the runner saves the latest report to `jobs.progress` at most once a
   second (fenced by attempt) and once more before finishing. The owner's
   browser polls `/api/videos/{id}/pipeline` every 2 s, gets video, upload,
   job and `serverTime`, and a pure function builds the stages. Polling
   stops when the video is ready or failed.

6. **Why polling and not WebSockets or SSE?**
   Data changes about once a second; polling every 2 s is nearly as fresh,
   uses the same request path and cookie as everything else, needs no
   long-lived connections through Next's proxy, nginx and the CDN, and has
   no reconnect logic. It costs a small request every 2 s per open studio,
   only while something is processing, and 10 s in background tabs. At a
   larger scale or for many watchers per job, SSE would be worth it.

7. **Why does the API send `serverTime`?**
   To show "running for 12 s" the page needs "now". The viewer's clock can
   be minutes off; using the server's time with server-side timestamps keeps
   both ends from the same clock family. Likewise the queue wait uses two
   database timestamps and step durations use two worker timestamps; we
   never subtract across machines.

8. **What does a creator see when processing fails, and why not the real
   error?**
   `failure_reason`: for a bad file, the error's own user-facing message
   ("video is 12m0s long; the limit is 10m0s"); for anything else a generic
   "failed several times on our side, an operator can retry". The raw
   `last_error` may contain temp paths, internal hosts, FFmpeg output, so it
   stays server-side; a test asserts it never appears in the response.

9. **How do you stop one user seeing another's pipeline or editing their
   video?**
   Routes require a session; the pipeline handler compares the video's
   owner to the user; the update puts `owner_id = $user` in the WHERE.
   Others get 404, the same as a missing video, so existence does not leak.
   Unknown JSON fields are rejected, so a PATCH cannot sneak in a status.

10. **What did the end-to-end test catch that unit tests did not?**
    A race in the M2 uploader: the blob URL was revoked while the hidden
    video element was still reading it, giving intermittent console errors.
    Unit tests do not run a real media element. The e2e also checks
    layout on a phone (no sideways scroll, one column) and treats console
    errors as failures.

## 5 teach-back questions for you (answer in chat)
1. Explain to a non-engineer why "page 2" of a feed can show a video you
   already saw on page 1 with OFFSET, and how the cursor avoids it.
2. Walk through what happens, from the worker to the screen, between
   FFmpeg reaching 57% and the studio showing "57%". Where can that number
   be up to ~3 s old, and why is that acceptable?
3. A creator says "my video failed, why?". What do they see, what do you
   look at, and why are those two different things?
4. Why does the runner save progress one last time *before* calling
   Complete or Fail, and why not when the lease was lost?
5. What would you change to show the pipeline to 10,000 people watching the
   same job (say, a live event upload)?
