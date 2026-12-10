# `web/lib/api.ts`

## What this file is for
A tiny typed client for the Go API. Every page and the uploader call
`api<T>(path, {method, body})` instead of writing `fetch` by hand.

## TypeScript concepts introduced here
- **`export type User = {...}`**: a type alias describing an object's shape.
  It exists only at compile time (erased from the JavaScript the browser
  runs); it lets the editor and `tsc` catch typos like `me.user.canUplaod`.
- **Union of string literals**: `status: "active" | "completed" | ...` means
  only those exact strings are allowed.
- **Optional property**: `uploadedParts?: ...` may be missing.
- **Generics**: `api<T>(...): Promise<T>`. `T` is a type parameter chosen by
  the caller: `api<Me>("/me")` returns a `Promise<Me>`. Note: TypeScript
  **trusts** this; it does not check at runtime that the server really sent a
  `Me`. Our types mirror the Go structs' JSON tags by hand.
- **`class ApiError extends Error`** with `public status`, `public code`:
  constructor parameter properties (declaring and assigning a field in one go).

## Why the shapes match the Go code
`User`, `Channel`, `Upload` mirror the `json:"..."` tags in `pkg/store`. If I
rename a JSON field in Go, I must rename it here. (Generating these types from
an OpenAPI spec would remove that risk; not worth it at this size.)

## `api<T>()`, line by line
- `fetch("/api" + path)`: **same origin**, so the browser attaches the
  HttpOnly session cookie automatically. No token is ever visible to
  JavaScript, so a script injected into the page (XSS) cannot steal it.
- Header `Content-Type: application/json` on anything that is not GET: the
  API rejects non-JSON POSTs as a CSRF defence (M1), so even calls with no
  data send `{}`. DELETE sends the header but no body.
- `204 No Content` → return `undefined` (there is no JSON to parse).
- `res.json().catch(() => ({}))`: an error page that is not JSON (e.g. the
  proxy's HTML "502 Bad Gateway") must not crash with a parse error.
- Non-2xx → `throw new ApiError(status, code, message)`.
- **Network failures are not caught.** `fetch` rejects with a `TypeError`
  when there is no network at all. Letting it through is deliberate: the
  uploader distinguishes "the server said no" (`ApiError`: do not retry a
  `403`) from "offline" (`TypeError`: wait and retry).

## M5 changes
Types for `GET /api/videos/{id}`, copied from docs/API.md:
- `WatchVideo`: `status` is a **union of string literals**
  (`"uploading" | ... | "ready"`), so TypeScript catches typos like
  `"Ready"`. Nullable fields (`durationMs`, `width`, `publishedAt`) are typed
  `| null` because the API sends `null` before processing.
- `Playback`: the URLs and the renditions summary.
- `Watch = { video: WatchVideo; playback: Playback | null }`: the `| null`
  forces the page to handle "not ready yet" before using the player.

These types are a hand-written copy of the Go structs: if the API changes,
both must change (an OpenAPI generator could automate this later; for a
handful of endpoints a copy is simpler).

## M6 changes
New types mirroring docs/API.md: `VideoCard`, `CardPage`, `ChannelPage`,
`VideoStatus` (a union of the seven statuses), `StepTime`, `JobProgress`
(the worker's progress JSON), `StudioVideo` and `PipelineInfo`. They are
hand-written: if the Go JSON changes, these must change too (the e2e tour
would catch a mismatch).

## M7 changes
- Types `DayCount {day, views, watchMs}`, `ChannelAnalytics {days, daily,
  videos, flushIntervalMs}` and `VideoAnalytics {views, watchMs, durationMs,
  daily, retention}`, mirroring the Go JSON.

## M8 changes
- `SystemStats` type: the shape of `GET /api/system` (queue, workers,
  jobsPerMinute, lastHour, last24h with a nullable speed, cdn with a
  nullable hit rate and a note, refreshMs).
