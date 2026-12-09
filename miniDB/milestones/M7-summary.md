# M7 summary: HTTP API, visitors, live events, crash lab

## What was built and why
Until M7 the database could only be used from C++ or the `minidb_sql` shell on the same machine. M7 puts
it behind an HTTP API so the dashboard (M8) and anyone on the internet can use it, and makes the engine's
inner life *observable*: splits, evictions, log flushes, commits, deadlocks, and a real crash with recovery.

```mermaid
flowchart LR
    B["browser"] -->|"POST /api/session"| V["VisitorManager: token, prefix, Session, limits"]
    B -->|"POST /api/query (token)"| A["ApiServer (cpp-httplib, 48 threads)"]
    A --> S["visitor's Session (policy: namespace, read-only shared, timeout)"] --> E["engine"]
    E -->|"Publish"| EV["EventLog: ring of 4,096 + counters"]
    EV -->|"every 250 ms"| SSE["GET /api/events (SSE)"] --> B
    A -->|"tree, bufferpool, wal, metrics"| E
    A -->|"crashlab/run"| CL["CrashLab thread"] -->|"fork + exec, SIGKILL"| W["worker process (own database)"]
    CL -->|"fork + exec"| R["recovery process: verify total 20,000"]
```

- **Engine support:** an event log (ring buffer + exact counters) fed by the buffer pool, B+ tree, log,
  lock manager and transaction manager; `DROP TABLE` (with a graveyard so stale pointers stay safe); index
  key decoding for the tree view; statement deadlines (`thread_local`); session policies for visitors.
- **Server:** JSON writer, visitor manager (ADR 0032), seeded shared data, crash lab with a separate worker
  program (ADR 0033), the HTTP API with CORS, limits and Server-Sent Events (ADRs 0004, 0005, 0034).
- **Docs:** `docs/API.md` with responses captured from a running server, ARCHITECTURE (server components,
  request and crash-lab flows, lock order), README.

## Verified results
| Check | Result | Source |
|---|---|---|
| Tests in Release, ASan+UBSan, TSan | 248 / 248 in each | local; CI |
| Crash-lab runs (worker killed with SIGKILL mid-transfer, recovered in a new process) | 200 / 200 verified; recovery median 12.1 ms, p99 19.4 ms | `bench/results/crashlab_runs_2026-12-09.md` |
| First server start (seeding 60,200 rows, 6 indexes) / later starts | 5.6-6.4 s / ~0.06 s | `bench/results/server_startup_2026-12-09.md` |
| Disk after seeding: data file / write-ahead log | 11 MB / **1.59 GB** | same |
| Visitor isolation, limits, timeouts, DROP TABLE durability | 5 tests | `sql_policy_test` |
| API end to end on a real port, incl. real crash-lab runs | 12 tests | `server_test` |
| Bugs re-introduced to check that the new tests catch them | 6 / 6 caught | see below |

All measurements on a shared cloud VM (4 vCPUs, KVM), not a dedicated machine.
API throughput (requests per second) was **not** measured in M7; it belongs to M9.

## Problems found and fixed
Most of these were found while writing these notes, by reading each file line by line. That is the
strongest argument for writing walkthroughs.

| Problem | How it was found | Fix |
|---|---|---|
| **Data race in `BufferPoolManager::Snapshot`**: it read page bytes without the page latch ("a stale value is fine for a display": wrong, a data race is undefined behaviour) | a new test polling snapshots during inserts, under TSan | try-latch each page; a page being written shows as `busy`. Waiting would invert the lock order (page latch before pool mutex). |
| **Spoofable client address**: the first `X-Forwarded-For` entry (client-controlled) was used for the per-IP limit | reading `ClientIp` | use the last entry (appended by the trusted proxy); test with fake entries, checked against the old code |
| **Event stream went silent** for a client resuming with a `since` from a previous server run | reading `EventLog::Since` | clamp `since` to the newest event |
| **The stream test could not fail**: it matched the counter name `"commit"` in every tick; with events broken it hung instead | re-introducing the bug to check the test | match `"commit",` (event form); the viewer gives up |
| **Unbounded event detail**: a visitor's 16 KB "first word" stored in each event and sent to every viewer | reading the query handler | first word, uppercased, at most 16 characters |
| **Crash-lab worker inherited the server's open database files** (seen in `/proc/<pid>/fd`) | inspecting a live worker | `O_CLOEXEC` on every engine `open` and on the pipe; a test checks every descriptor |
| **Crash-lab worker inherited blocked SIGTERM / SIGINT** (`SigBlk 0x4002`) | `/proc/<pid>/status` | clear the mask in the child before `exec` |
| Parent-death signal race (server dies between `fork` and `prctl`) | reading `Spawn` | child checks `getppid()` after `prctl` |
| **Lab database reused across runs**: its log (never truncated) grew with every run of a public demo | reading `RunOnce` | fresh lab database per run (test checks the second run starts fresh) |
| **Seeding not restartable**: a crash during the first start left partial shared data forever | reading `SeedSharedData` | the index created last marks completion; otherwise drop and redo (test) |
| **Rate limiter kept one entry per address ever seen** (slow memory leak) | reading `Sweep` | prune addresses outside the window (test, checked against the old code) |
| Visitor prefix collisions not checked (32 random bits) | reading `Create` | draw again while in use |
| Malformed numeric parameters gave 500 (`std::stoul` throws) | reviewing the API for docs | strict parsing, 400 |
| Startup failures ended in `std::terminate` | testing a bad data directory | catch in `main`, print, exit 1 |
| `docs/API.md` first draft had an invented event example and a wrong `time_ms` meaning | capturing real responses | every example now captured from a running server |
| Build: `const` mutex in `RecentLsns`; missing field initializer; TSan options missing for server tests under ctest | compiler / ctest | `mutable`; explicit initializer; ctest ENVIRONMENT |

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| Engine and API in one process (ADR 0004) | Handlers read tree nodes and frames directly; a crash of the server is a crash of the engine. |
| Visitors: shared read-only tables + private namespace by name prefix (ADR 0032) | One shared engine for the dashboard to show; isolation is a naming rule in the SQL layer, guarded by tests, not storage separation. |
| Crash lab kills a separate worker, not the server (ADR 0033, supersedes 0015) | Everyone's session survives the demo; the crashed database is a small lab database, not the shared one. |
| SQL errors are HTTP 200 with `ok: false` (ADR 0034) | Status codes describe the request, not the SQL. |
| SSE batched every 250 ms from a 4,096-event ring | Bounded memory and browser load; individual events can be missed (`missed` says how many), counters stay exact. |
| Statement timeout via `thread_local` deadline checked per row | No constructor changes; lock waits are not interrupted (visitors cannot block each other). |
| Dropped tables kept in a graveyard; pages never reused | No use-after-free for in-flight statements; the data file only grows until a restart. |

## Open issue that needs your decision before deployment (M10)
**The write-ahead log is never truncated.** Seeding alone writes 1.59 GB; every visitor's write and every
checkpoint adds more. Free hosting tiers typically have small disks (to be checked against current pricing
pages before choosing, as agreed). Options:
1. **Truncate the log after a checkpoint** when no transaction is running (sharp checkpoints already
   guarantee everything before them is on disk). Moderate change in `LogManager` + recovery; a crash test must
   cover a crash during truncation.
2. **Smaller log records** (per-slot "physiological" records instead of byte-range images, ADR 0017's planned
   optimization): roughly a 100x smaller log, much larger change.
3. Seed less data (e.g. 10,000 orders) to shrink the first-start log, as a stopgap.
Recommendation: 1 now (M9), 2 later if time allows.

## How to run it
```bash
cmake -B build -G Ninja && cmake --build build
./build/minidb_server --data data --port 8080
curl -s -X POST localhost:8080/api/session
ctest --test-dir build                                   # all tests, including the server's
bench/server_startup.sh build /tmp 3
bench/crashlab_runs.sh build /tmp 200 1
```

## 10 interview questions (with model answers)

**1. Why did you put the HTTP server in the same process as the database?**
The dashboard needs internal state (B+ tree nodes, buffer pool frames, the log tail) that only the engine
has. In-process, a handler just reads it under the right latch; a separate gateway would need an IPC protocol
for each view. The cost is that a server bug can take the engine down, and the thread-per-connection model
does not scale to thousands of clients, which a demo does not need.

**2. How do you stop one visitor from hurting the others?**
Per visitor: a token bucket (10 requests/s, bursts of 20), one request at a time (a second gets 409), 5 tables
of 10,000 rows, 1,000 result rows, a 2 s statement timeout. Per server: 200 visitors, 10 new sessions per
address per minute, 32 event streams, 16 KB bodies. Shared tables are read-only, so visitors only take S
locks on them and cannot block each other.

**3. How does the statement timeout work, and what can it not interrupt?**
Each statement sets a `thread_local` deadline; executors and DML loops call `CheckDeadline()` per row, which
throws once time is up, and the session rolls the transaction back like any error. It cannot interrupt a
thread sleeping in a lock wait, which is acceptable because visitors cannot block each other.

**4. Why Server-Sent Events and not WebSockets?**
The live feed only flows server to browser. SSE is plain HTTP, the browser's `EventSource` reconnects by
itself, and there is no upgrade handshake or framing to implement. Requests the other way are ordinary POSTs.

**5. How do you keep a burst of events from overwhelming the browser or the server?**
Components publish into a 4,096-entry ring buffer; each viewer has a cursor and receives one batch every
250 ms with at most 200 events and all counters. A slow viewer is told how many events it missed; counters
stay exact. Memory is bounded no matter how slow a viewer is.

**6. How do you crash the database for real without taking the demo down?**
A separate worker program does bank transfers on its own database. The server forks and execs it, SIGKILLs it
after a random delay, then runs recovery in a fresh process and checks the total is exactly 20,000 and the
index matches the table. The server and every visitor's session stay up and watch.

**7. What is dangerous about fork in a multithreaded program, and how did you handle it?**
`fork` copies only the calling thread; any mutex another thread held (including malloc's) stays locked forever
in the child. So the child only makes async-signal-safe system calls (prctl, sigprocmask, dup2, close) and then
`exec`s, which replaces the program. argv is built before the fork. Descriptors are close-on-exec and the
child clears the inherited signal mask, both found by inspecting a real worker in `/proc`.

**8. Tell me about a concurrency bug you found.**
The buffer pool snapshot for the dashboard read each frame's page-type bytes without the page latch, which I
had justified as "a stale value is fine". TSan reported a data race as soon as a test polled snapshots during
inserts: in C++ a race is undefined behaviour, not a stale read. Waiting for the latch would invert the lock
order (page latch before pool mutex) and could deadlock, so I try-latch and show the page as busy.

**9. How do you identify clients behind a proxy, and what went wrong at first?**
The proxy appends the client's address to `X-Forwarded-For`; everything before that entry is client-supplied.
I first took the first entry, which let anyone pick a new address per request and escape the per-address
limit. The fix takes the last entry and only when configured to trust a proxy; a test sends fake entries.

**10. How did you make sure the API documentation is true?**
Every example response in `docs/API.md` was captured from a running server. Drafting from memory had
produced an invented event example and a wrong description of a timestamp field, both caught that way.

## 5 teach-back questions for you
1. Draw what happens, thread by thread, from `kill -TERM <server pid>` until the process exits. Which object is
   destroyed first and why that order?
2. A visitor sends `BEGIN`, an INSERT into their own table, then closes the tab. List everything that happens
   over the next 30 minutes, and which locks exist at each point.
3. Explain why `Snapshot` may not simply call `RLatch()` on each page, with a concrete two-thread schedule that
   deadlocks.
4. Event numbers 1..10,000 have been published; a viewer last saw 3,000 and asks with max 200. What does
   `Since` return and what is `missed`? And for a viewer passing `since=50,000`?
5. Why does the crash lab's verification (total = 20,000) prove atomicity but not that no committed transfer
   was lost? What would you add to check the second?
