# `web/lib/pipeline.ts`

## What this file is for (plain English first)
Turns the box office's answer about one film in editing into the **list of
stages the director sees**: delivered → waiting for an editor → each
editing step → ready (or failed), each marked done / running / not yet /
failed, with how long it took and a short detail ("1280x720, 0:20",
"240p · 360p · 720p · 57%").

```mermaid
flowchart TD
    I[PipelineInfo from the API] --> U[1. Upload stage<br/>from uploads row]
    I --> Q[2. Queue stage<br/>job.createdAt → startedAt, or retryAt]
    I --> W[3. Worker steps<br/>from job.progress.steps]
    I --> E[4. Ready / Failed<br/>from video.status + failureReason]
    U & Q & W & E --> S[stages + totalMs]
```

## Concepts introduced here
- **Separating logic from rendering**: all the decisions ("is this step
  failed or running?") live in a pure function that tests can call with a
  plain object. The component only draws. This is the most testable shape
  for UI logic.
- **"now" from the server** (`p.serverTime`), so durations of running
  stages use the same clock family as the timestamps.
- **Clock domains**: queue wait = `job.startedAt - job.createdAt` (both
  database clock); step durations = `endedAt - startedAt` (both worker
  clock). Never subtract a worker time from a database time.
- **Terminal states**: statuses that never change again (`ready`, `failed`,
  `removed`, `abandoned`). Polling stops on them.

## Block by block
- `Stage` type and `WORKER_STEPS`: keys match the worker's step names in
  `transcode.go`; labels are written for creators.
- `isTerminal(status)`.
- `buildTimeline(p)`:
  1. **Upload**: no upload row → done (or active while uploading); active →
     running for `now - createdAt`; completed → its duration and size;
     aborted/expired → failed with a reason.
  2. **Queue**: no job → pending; `retryAt` set → active, "Attempt N of M
     failed; retrying in X"; no `startedAt` → active "Queued" with the wait
     so far; else done with the wait (and a note on attempt > 1 that the
     time includes earlier attempts).
  3. **Worker steps**: for each known step, look it up in
     `progress.steps`. Ended → done with duration. Started but not ended →
     active if the job is running, otherwise **failed** (the attempt died in
     that step). Not reached → pending, except a ready video processed
     before M6 (no step data) shows them as done. Probe gets the size and
     duration as detail; encode gets the renditions and, while running, the
     percent. All renditions share one percentage because one FFmpeg pass
     makes them together.
  4. **End**: Ready (done), Failed (with `failureReason`), or pending.
- `totalMs`: `publishedAt - upload.finishedAt` for a ready video: "upload
  finished to ready", the number a creator actually feels and the one in
  the README.

## Tests (`pipeline.test.ts`)
Six tests; see `pipeline.test.ts.md`.

## What would break if removed
The studio would have no pipeline view; or, if this logic were inlined in
the component, it would be much harder to test the failure and retry
cases, which are rare in manual testing.
