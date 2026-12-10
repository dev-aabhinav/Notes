# `apps/web/src/lib/lab-stream.ts`

## Purpose
Reads the Concurrency Lab's **streamed** answer while the storm is running.

## Newline-delimited JSON (NDJSON)
The API writes one JSON object per line as things happen (start, progress
every 50 ms, a result per strategy, done). The browser reads the response
body as a stream instead of waiting for the end.

## `readNdjson(body)` (an async generator)
- `body.getReader()` gives byte chunks as they arrive.
- `TextDecoder.decode(value, { stream: true })`: a chunk may end **in the middle
  of a multi-byte character** (₹ is 3 bytes); `stream: true` keeps the partial bytes for the next chunk.
- A chunk may also end in the middle of a **line**: keep the unfinished tail in
  `buffer`, yield every complete line, skip blank lines.
- At the end, parse whatever is left (a last line without `\n`).
- `async function*` + `yield`: the caller writes `for await (const e of readNdjson(...))`.

## `startLabRun(body, onEvent, signal)`
POSTs the run. If the answer isn't OK (validation, 401, 409 SLOT_NOT_FREE,
LAB_BUSY, 429), it's a normal JSON error → `toApiError`. Otherwise feed each
event to `onEvent`. `signal` lets the page stop watching.

## Why not EventSource (SSE) or WebSockets?
EventSource only does GET (no request body). WebSockets need extra server
plumbing. A streamed `fetch` response is one ordinary request.

## Tests
`lab-stream.test.ts`: one event per line; a line (and a ₹) split across
chunks; last line without newline; blank lines.
