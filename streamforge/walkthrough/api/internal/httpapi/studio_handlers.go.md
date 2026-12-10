# `api/internal/httpapi/studio_handlers.go`

## What this file is for (plain English first)
The director's private office: "show me all my films in any state", "show
me exactly where this film is in editing, step by step, with times", and
"change its title and description". Only the director gets answers; anyone
else is told the film does not exist.

```mermaid
flowchart TD
    G[GET /api/videos/id/pipeline] --> L{logged in?}
    L -- no --> U[401 by requireUser]
    L -- yes --> P[PipelineOf]
    P --> O{exists and caller is owner?}
    O -- no --> N[404 not_found]
    O -- yes --> R[video + upload + job + serverTime]
    R --> X[never last_error]
```

## Concepts introduced here
- **Owner-only resources answered with 404**, not 403 (see M5's
  `video_handlers.go`): no information about other people's videos leaks.
- **Two kinds of error text**: `jobs.last_error` is for operators (FFmpeg
  output, temp paths, storage errors); `videos.failure_reason` is for the
  creator. This handler only ever sends the second.
- **`serverTime`**: the page computes "running for 12 s" as
  `serverTime - startedAt`, both from server-side clocks. Using the
  viewer's own clock would be wrong if their computer is minutes off.
- **Derived field** `retryAt`: a pending job with attempts > 0 failed and is
  waiting; its `run_at` is when it will be retried. The API derives this so
  the browser does not need to know queue internals.
- **`json.RawMessage` pass-through** for `progress`.

## Block by block
- `studioListSize = 100`: demo accounts have a small quota (ADR 0019), so
  no pagination yet; the comment says so.
- `studioVideo`: `posterUrl` is a pointer, set only when ready (before that
  the poster file does not exist and the browser would show a broken image).
- `handleMyVideos`: `MyVideos(user)` → map to JSON, add poster and job.
- `pipelineResponse` and its parts: the field is called `attempt` (the
  current attempt number) in the JSON while the database column is
  `attempts`, because that reads correctly in the UI ("Attempt 2 of 5").
- `handlePipeline`: one combined condition for "not found, bad id, or not
  yours" → 404. Then builds the response; sets `RetryAt` as above.
- `updateVideoRequest` / `handleUpdateVideo`: `decodeJSON` (rejects unknown
  fields and non-JSON content types, the CSRF defence from M1). Title is
  trimmed and must be 1-100 **runes** (characters, not bytes: "é" is 2
  bytes). Description reuses `validDescription` (≤ 5000). The store does
  the owner check. The response echoes the saved values (trimmed title) so
  the form can show exactly what was stored.

## Tests (`studio_handlers_test.go`)
See `studio_handlers_test.go.md`.

## What would break if removed
- The owner check: anyone could watch anyone's processing and read titles
  of unpublished videos.
- Not sending `last_error`: if someone "simplified" by returning the whole
  job row, temp paths and tool output would reach browsers. The test
  guards this.
