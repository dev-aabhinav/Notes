# Walkthrough: `server/src/api.cpp` (M7)

```mermaid
flowchart TD
    REQ["HTTP request (one of 48 pool threads)"] --> R{"route"}
    R -->|"POST /api/session"| S["VisitorManager::Create (429 per IP / full)"]
    R -->|"POST /api/query"| A["Authorize: token (401), bucket (429)"] --> L{"try-lock visitor (409)"} --> X["Session::Execute"] --> J["JsonWriter -> 200"]
    R -->|"GET tables / tree / bufferpool / wal / metrics"| I["read engine state"] --> J
    R -->|"GET /api/events"| E["stream slot (503 if 32 open)"] --> T["every 250 ms: EventLog::Since + metrics"]
    R -->|"crash lab"| C["CrashLab::Start (202 / 409 / 503) / GetStatus"]
    J --> P["post-routing: CORS headers"]
```

## Helpers (anonymous namespace)
- `SendJson`, `SendError`: every error body is `{"error": "..."}`.
- `UintParam` (line 37): a query parameter must be plain digits (at most 19, so it always fits in 64 bits).
  The first version used `std::stoul`, which accepts "12abc" and throws on "abc", which became a 500. Now
  it is a 400 (test: `IntrospectionEndpoints`).
- `Display` (line 45): strip a visitor's prefix from a table/index name.
- `PageKind` (line 50): page type number -> "leaf" / "internal" / "heap" / "busy" / "other".
- `RenderValues` (line 62): decoded key values as text, `(pune, 30)` for composite keys.

## Constructor (line 74)
- `new_task_queue`: httplib calls this to create its worker pool; we give it 48 threads (ADR 0034: 32 for
  streams at most, the rest for requests).
- `set_payload_max_length`: bodies over 16 KB get 413 before any handler runs.
- Read/write timeouts of 10 s: a client that connects and sends nothing cannot hold a thread forever.

## `ClientIp` (line 105)
Behind a proxy (`--behind-proxy`), the client's address is the **last** `X-Forwarded-For` entry, the one our
proxy appended. **The first version took the first entry**, which is whatever the client sent: anyone could
claim a fresh address per request and escape the 10-sessions-per-minute limit. Found while writing this
walkthrough; test `ForwardedForCannotBeSpoofed` (15 requests with varying fake first entries: exactly 10
succeed), checked by putting the old code back (the test fails).

## `Authorize` (line 121)
Token -> visitor (401), token bucket (429), `Touch()` (last seen = now).

## `Routes` (line 182)
- **CORS** (line 187): a *post-routing* handler adds the headers to every response, including errors.
  `OPTIONS` (the browser's preflight before a POST with a custom header) gets 204.
- **Exception handler** (line 193): a handler that throws becomes a 500 with the message.
  **C++:** `std::exception_ptr` holds "some exception" of unknown type; `std::rethrow_exception` inside a
  `try` is the standard way to get at it and catch it by type.
- **Error handler** (line 203): turns httplib's bare 404 / 413 into JSON bodies.

### `POST /api/query` (line 244)
1. Authorize; an empty body is 400.
2. **`try_to_lock` the visitor's mutex** (line 251): if another request of the same visitor is running, 409
   at once. Waiting would let one visitor queue up requests on many threads; refusing keeps each visitor to
   one thread.
3. `v->session` is null if the sweeper expired the visitor between `Find` and the lock: 401.
4. Execute, then publish a `query` event whose detail is the statement's first word, **uppercased and capped
   at 16 characters**. It was uncapped at first: one visitor could put a 16 KB "word" into each of the 4,096
   ring slots and into every viewer's stream (test `QueryEventsCarryAShortStatementKind`).
5. Serialize the result.

### `GET /api/tables` (line 305)
Shared tables, plus the visitor's own if a valid token is sent; other visitors' tables are skipped.
Row counts come from the planner's statistics.

### `GET /api/tree` (line 349)
Breadth-first from the root with a `std::deque` as the queue (line 379), one page at a time under a read
latch (`FetchPageRead`, line 388), at most `max_nodes`. Keys are decoded with the index's codec. Between two
pages a writer may split or merge nodes, so the picture can be momentarily inconsistent. It can never be
*wrong* in a dangerous way: page ids are never reused (no free list), so a stale child id still points to a
page of this tree (or a zeroed page, read as an empty node).

### `GET /api/bufferpool`, `/api/wal`, `/api/metrics`
Compact frame arrays (`[frame, page, pins, dirty, kind]` arrays instead of 1,024 objects that would repeat five key names each), the
last log records described by `LogRecord::Describe`, and all counters (`MetricsJson`, line 137).

### `GET /api/events` (line 489): Server-Sent Events
```
event: tick
data: {"batch":{"seq":...,"missed":...,"events":[...]},"metrics":{...}}
(blank line)
```
- Slot accounting: `fetch_add` and give back at once if over the cap (503).
- `since` is validated, then **clamped** to the newest event: a cursor from a previous run of the server
  (numbers restart at 1) would otherwise get nothing until this run caught up (fixed while writing these
  notes; the test resumes with `since=999999999999`).
- `set_chunked_content_provider` (line 505): httplib calls our lambda again and again on the request's
  thread; each call sleeps one interval (250 ms), then writes everything new as one message. Returning
  `false` ends the stream (server stopping, or the client went away: `sink.is_writable()`).
- The **releaser** lambda (line 536) runs when the stream ends *however* it ends, and gives the slot back.
- `cursor` is a `std::shared_ptr<std::uint64_t>`: the provider lambda is copied by httplib, and all copies
  must share one cursor. (A plain captured integer would be copied, and each copy would advance its own.)

### Crash lab routes (lines 539, 558)
`run` needs a token (and so the rate limit) and returns 202 with the run number; status needs none.

## Edge cases
- A client that disconnects mid-query: the query still finishes (it holds locks; aborting mid-statement is
  not supported); the response is discarded.
- Server stopping: `stopping_` ends streams at their next tick, so `Stop()` does not wait for clients.

## M8 changes
- `VisibleIndex` (line 138): factored out of the tree handler so both tree endpoints apply the same visibility rule.
- **`GET /api/tree/path` (line 554).** `key` is 1..n comma-separated values for the index's first columns. Each
  value is parsed for its column's type: integers must be plain digits with an optional minus (at most 18 digits,
  so `std::stoll` cannot overflow); strings must fit the column's length. Then `codec.LowerBound(values)` (the
  smallest key with that prefix) is searched with `SearchPath`, and `found` says whether the key at the leaf
  position starts with those values. Bad input is 400 with a message naming the column.
- **`POST /api/loadtest` (line 621)**: token (so the rate limit applies), workload check (400), `Start` (409
  with the reason), 202 with the run number. **`GET /api/loadtest` (line 645)**: the status, with the series as
  compact arrays `[t_ms, ops_per_s, p50_us, p99_us, reads, writes]`.
- **Body-less POSTs (session, load test, crash lab)** are registered with a third parameter, `const
  httplib::ContentReader&`. httplib then calls the handler *before* reading a body. Without it, a POST with no
  `Content-Length` header (plain `curl -X POST`, as in the README) made httplib read "until the connection
  closes", which only ended at the 10 s read timeout: every such request took 10.0 s (measured with curl's timer;
  0.4 ms with the fix). HTTP/1.1 defines such a request as having no body; browsers always send
  `Content-Length: 0`, which is why the dashboard never saw it. Found when a captured "already running" 409
  came back as "cooling down": the first POST had taken 10 s, so the run was over. The latest httplib (v0.70)
  reads such requests the same way, so upgrading would not have fixed it.
