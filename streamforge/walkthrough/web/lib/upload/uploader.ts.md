# `web/lib/upload/uploader.ts`

## What this file is for (plain English first)
The browser half of the upload: the courier. It cuts the file into parts,
gets a pass for each from the API, drives each part straight to storage
(three at a time), retries when the road is blocked, and when the network
dies it waits and later carries **only the parts that did not arrive**.

The single most important design idea: **resume and start are the same
operation.** Every (re)start asks the server "which parts does storage
hold?" and sends the rest. So a network drop, a pause, a tab reload and a
first start all go through one code path, and there is no special "resume
mode" to get wrong.

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> uploading: start()
    uploading --> paused: pause()
    paused --> uploading: start()
    uploading --> offline: a part failed 5 times (network)
    offline --> uploading: "online" event, 15 s timer, or Resume button
    uploading --> completing: all parts sent
    completing --> done
    uploading --> failed: server refused (4xx)
    failed --> uploading: Resume
    uploading --> aborted: abort()
    paused --> aborted: abort()
```

## Types and constants
- `UploadState`: the eight states above.
- `UploadSnapshot`: what the UI renders (state, bytes uploaded, total,
  video id, error). The component never reads the class's internals.
- `CONCURRENCY = 3`: parts in flight at once. One connection rarely fills a
  fast uplink because of TCP slow start and per-request latency; three
  usually does. More would make each part slower and waste more work when the
  network drops.
- `MAX_ATTEMPTS = 5` per part, then the whole upload goes `offline`.
- `OFFLINE_RETRY_MS = 15_000` (the `_` is just a digit separator).

## Class fields
- `upload`: the server's upload record, once created or found.
- `doneBytes`: bytes of parts that finished.
- `inFlight: Map<part, bytesSentSoFar>`: progress of parts being sent.
  Progress shown = `doneBytes + sum(inFlight)`.
- `xhrs: Set<XMLHttpRequest>`: requests in progress, so they can be cancelled.
- **`runId`**: see below; the key to cancelling cleanly.
- `offlineTimer`: the 15 s retry timer.

## Concept: the `runId` (a generation counter)
JavaScript cannot kill a running async function. When the user presses
Pause, the three workers are still in the middle of `await`s. So every
`start()` takes a new number (`const run = ++this.runId`) and passes it
down. Pause, abort and failure **increment** `runId`. After every `await`,
workers check `if (run !== this.runId) return;`: "am I still the current
run?" Stale workers quietly stop. Combined with `cancelInFlight()`
(aborting the XHRs), pause is immediate and nothing from an old run can
change the state of a new one.

*Without it:* pause, then resume quickly, and the old run's workers would
keep sending parts alongside the new run's, both updating progress and both
eventually calling `complete`.

## `constructor`
Registers `window.addEventListener("online", this.handleOnline)`. The
browser fires `online` when connectivity returns.
`handleOnline` is an **arrow function stored in a field**, so `this` inside
it always means the Uploader (a normal method passed as a callback loses its
`this`), and the same function object can later be passed to
`removeEventListener`.

## `snapshot()`
Builds the `UploadSnapshot`. `emit()` sends it to the `onChange` callback.

## `start()`, step by step
1. Clear the offline timer; take a new `run`; state `uploading`.
2. `findOrCreate()` (only the first time): reuse an unfinished upload of
   this exact file, or create one.
3. `GET /uploads/{id}`: **ask the server what storage holds.**
   - `completed` already → just `finish()` (a previous complete succeeded
     but its response was lost).
   - not `active` (expired or aborted on the server) → forget it, error.
4. `doneBytes` = sum of stored parts; `queue = missingParts(...)`.
5. **Worker pool**:
   ```ts
   const worker = async () => {
     for (let n = queue.shift(); n !== undefined; n = queue.shift()) {
       await this.sendPartWithRetry(n, run);
       if (run !== this.runId) return;
     }
   };
   await Promise.all(Array.from({ length: CONCURRENCY }, worker));
   ```
   Three async functions share one queue. Each takes the next part number
   (`shift` removes the first element), sends it, takes another. JavaScript
   is single-threaded, so `shift()` never hands the same part to two workers:
   no lock needed (unlike Go goroutines). `Promise.all` waits for all three.
   **Concept: `Promise.all`** resolves when every promise resolves, and
   **rejects as soon as any one rejects**.
6. All parts sent → `finish(run)`.
7. **`catch`**: if this run is already stale (paused/aborted), ignore.
   Otherwise one part failed for good, so stop the **siblings** too
   (increment `runId`, cancel in-flight requests): `Promise.all` rejecting
   does not stop the other workers by itself. Then:
   - network error (`TypeError`) → `offline`, and arm the 15 s timer;
   - anything else (e.g. `409 upload_gone`) → `failed` with the message.

## Why the 15 s timer exists (a bug the e2e test found)
The first version only resumed on the `online` event. In the Playwright run
the network came back in two steps; the `online` event fired, the resume
attempt ran while the network was still cut, failed, and went back to
`offline`. The event never fires twice, so the upload would have waited
forever. Real networks do this too (Wi-Fi reconnects before DNS works;
captive portals). Now, while offline, it retries every 15 s anyway.

## `pause()` / `abort()`
- `pause`: cancel the timer, increment `runId`, abort XHRs, state `paused`.
  Parts already in storage stay there; `start()` will skip them.
- `abort`: the same, plus remove the `online` listener, forget the
  `localStorage` entry, `DELETE /uploads/{id}` (if that fails, the server's
  sweeper cleans up after 24 h), state `aborted`.

## `findOrCreate()`
- Looks up `localStorage[fingerprint]` → a saved video id.
  **Concept: `localStorage`**: a small per-site key/value store in the
  browser that survives reloads and restarts (strings only, about 5 MB).
- If found: `GET` it. Active or completed → reuse. An `ApiError` (404: gone
  or not ours) → forget the key and create a new upload. A network error is
  re-thrown so `start()` goes offline instead of creating a duplicate upload.
- Otherwise `POST /uploads` and save `videoId` under the fingerprint.

## `sendPartWithRetry(n, run)`
```
for attempt = 1, 2, ...:
  sign part n (a fresh URL every attempt)
  PUT it
  on error: if stale → stop; if ApiError < 500 → give up (throw);
            if attempt 5 → throw TypeError("network"); else sleep(backoff)
```
- **A fresh URL every attempt**: if a part waited longer than the URL's 15
  minutes (say, the laptop slept), the old URL would get `403`. Re-signing
  costs one small request and removes that whole class of bug.
- `4xx` from **our API** will not fix itself (403, 404, 409): stop at once.
  `5xx` and network errors are worth retrying.
- After 5 attempts it throws a `TypeError`, which `start()` treats as offline.

## `put(part, run)`: why XMLHttpRequest and not `fetch`
`fetch` cannot report **upload** progress in browsers today; XHR has
`xhr.upload.onprogress`, which fires as bytes leave. That powers the progress
bar.
- `this.file.slice(start, end)`: **lazy**. A `Blob` slice is a reference to a
  byte range; nothing is read into memory until the request streams it. So a
  1 GB file never sits in RAM.
- `onload`: 2xx → part done (`doneBytes += size`, remove from `inFlight`);
  other status (e.g. `403` expired URL) → reject, so it is retried.
- `onerror`/`ontimeout` → `TypeError("network")`, same as `fetch` would.
- `onabort` → a plain `Error("aborted")`; by then `runId` has changed, so the
  caller ignores it.
- **No `ETag` is read**: the server lists parts itself (ADR 0022), so storage's
  CORS rules do not need to expose that header.

## `finish(run)`
State `completing` → `POST /complete` → clear `localStorage`, remove the
listener, progress 100%, state `done`.

## `readDuration(file)`
Creates a hidden `<video>`, points it at `URL.createObjectURL(file)` (a
temporary `blob:` URL for the local file), sets `preload = "metadata"` so the
browser reads only the header, and resolves with `video.duration` on
`loadedmetadata`. `revokeObjectURL` frees it afterwards. If the browser cannot
parse the format it rejects, and `checkFile` reports "Could not read the
video's duration". The server re-checks the real duration with ffprobe in M4.

## What I would say in an interview
"The client has one algorithm: ask the server which parts storage has, send
the rest with three workers and jittered retries. Pause, network loss and
reload all reuse it. A generation counter makes cancellation safe because you
can't kill a JavaScript promise."

## M6 changes
**Bug fix in `readDuration`, found by the M6 product tour.** It loaded the
file into a hidden `<video>` through a `blob:` URL to read its duration,
then revoked the URL in `onloadedmetadata`. But the element can keep
reading the file after metadata arrives, and its next read failed:
`net::ERR_FILE_NOT_FOUND` in the console, intermittently (a race). Now a
`done()` helper first detaches the handlers, removes `src` and calls
`load()` (which aborts any read in progress), and only then is the URL
revoked. Three clean runs afterwards.

Interview angle: a resource released while something asynchronous still
uses it. The fix is ordering: stop the user, then free the resource.
