# `apps/api/src/cluster.ts` (M7)

## Purpose
The API's entry point (Docker `CMD`, `npm start`). Runs `WEB_CONCURRENCY`
copies of `server.ts` that share port 4000, so the API can use more than one CPU core.

*Clinic analogy:* one receptionist could only serve one patient at a time,
however many clerks (DB connections) were behind her. Cluster mode opens more
desks under one sign. The **manager** (primary process) serves nobody: she
opens desks, replaces a receptionist who faints, and tells everyone when the clinic closes.

## Why it exists (measured, not guessed)
k6 browsing at ~2,000 req/s: the one Node process sat at ~100% of one core,
search median 1.16 s. A bigger DB pool (30) made it *worse*. JavaScript runs on
one thread, so the fix is more processes. 2 processes: search p95 1.87 s → 415 ms at the same load.

## How it works
- Reads `WEB_CONCURRENCY`: 1–32 or `auto` (= `os.availableParallelism()`). Default 1.
- If it is 1, **or** this process is already a worker (`cluster.isPrimary` false):
  `await import('./server.ts')` → behaves exactly like before.
- Primary: `cluster.fork()` N times. Node's primary accepts connections on the
  port and hands them to workers round-robin (Linux default).
- **Crash → replace:** on `exit` (not during shutdown) fork a new one. If more than
  5 crashes in a minute, give up and exit 1 (a crash loop would hide a real bug;
  the host restarts the container).
- **Shutdown:** SIGTERM/SIGINT → send SIGTERM to each worker; each runs its own
  graceful shutdown (stop accepting, finish requests, close pool/Redis). Primary
  exits when all are gone, or after 15 s as a safety net.

## What changes with N processes
| Thing | Answer |
| --- | --- |
| Sessions, rate limits, caches, queues | already in Redis/Postgres → shared |
| Lab "one run per slot" lock | moved to a Postgres advisory lock |
| DB connections | N × `DB_POOL_MAX` — must fit the database plan (Neon free has limits) |
| Cache hit counters on admin page | per process (shown numbers are one process's) |
| Memory | ~N × one process |

## Trade-offs
- Doesn't help a one-slot booking storm: that's row contention in Postgres, not CPU (measured: not faster).
- On a host with < 1 CPU (free tiers) keep `WEB_CONCURRENCY=1`.
- Alternative: several containers behind a load balancer. Better across machines; combines with this.

## M8 change
After all forked API processes have exited, the primary runs the shutdown
hooks (the worker lives in the primary in all-in-one mode), then exits. Safety timer 15 s → 25 s.
