# miniDB: interview preparation (private)

Everything here is true and checkable: numbers come from `bench/results/` in the miniDB repository, stories from the
milestone summaries in this folder. Never claim more than this page says. If an interviewer asks something not covered,
"I didn't measure that" is a strong answer when it is the truth.

How to use it:
1. Learn the three pitches (section 1) until you can say them without notes.
2. Draw the whiteboard (section 2) from memory once a week.
3. Know the numbers (section 3) and where each comes from.
4. Practise the stories (section 4) out loud, two minutes each.
5. For depth, each topic sheet (section 5) points to the 10 interview questions of the matching milestone summary.
6. Do the teach-back questions at the end of each milestone summary (none answered yet: see the README's status table).

---

## 1. Pitches

**30 seconds.** "I built a relational database from scratch in C++17: storage engine, write-ahead logging with ARIES-style
crash recovery, B+ tree indexes, strict two-phase locking, and a SQL layer with a cost-based planner. It runs behind an
HTTP API with a React dashboard that shows the internals live: the B+ tree splitting, the buffer pool, the log, a real
kill -9 and recovery. I tested durability with thousands of randomized kills and simulated power losses, checked
exactly after every recovery, and every performance number I quote comes from a saved benchmark run."

**2 minutes.** Add, in this order:
- *Layers:* pages and a buffer pool with LRU-2; a disk-backed B+ tree; a write-ahead log where every page change is
  logged before it can reach disk; recovery in three passes (analysis, redo, undo) with compensation records.
- *Concurrency:* page latches with latch crabbing (optimistic first); a lock manager with intention locks, deadlock
  detection and three isolation levels.
- *SQL:* hand-written parser, binder with three-valued logic, statistics and a small cost model I calibrated against
  measured timings, Volcano executors, EXPLAIN ANALYZE.
- *Product:* public visitors get their own scratch tables next to read-only shared data, with rate limits and statement
  timeouts; a live event stream; a crash lab; a load test.
- *Rigour:* ASan, UBSan and TSan in CI; differential testing of SQL against a reference; mutation checks on the tests.
- *One result:* making read-only transactions skip the log raised reads from about 11,000 to about 70,000 per second.

**5-minute walkthrough.** Draw section 2, then tell one story from section 4 for whichever area the interviewer
reacts to (recovery -> the undo-order bug; performance -> read-only transactions; testing -> the hidden test race;
product -> the spoofable client address).

---

## 2. The whiteboard

Draw top to bottom, saying one sentence per box:

```
browser ── HTTPS ──> Caddy ──> minidb_server process
                                 HTTP API (visitors, limits, SSE) ──> event ring buffer
                                 SQL: parse -> bind -> plan (stats, cost) -> executors
                                 TableManager: heap (slotted pages) + secondary B+ tree indexes, row/table locks
                                 TransactionManager + LockManager (strict 2PL, deadlock detection)
                                 B+ tree (latch crabbing)
                                 Buffer pool (1,024 frames, LRU-2)  ──WAL rule──>  Log manager ──> .wal
                                 DiskManager ──> .db                         master record ──> .master
                               crash-lab worker process (own database), killed with SIGKILL
```

Then the two paths everyone asks about:
- **Commit:** changes logged (byte ranges + OP_END) -> COMMIT record -> fsync -> release locks. Pages flushed later.
- **Recovery:** analysis from the last checkpoint -> redo everything (page LSN check) -> undo losers (unfinished
  operations physically first, then finished ones logically, with CLRs).

---

## 3. Numbers to know (shared 4-vCPU cloud VM; all in `bench/results/`)

| What | Number | File |
|---|---|---|
| Random kills, tree workload, 4 threads (with and without power loss) | 1,000 / 1,000 each, also re-run after M9 | `crash_test_threads_m5_2026-12-09.md`, `crash_campaign_m9_2026-12-09.md` |
| Bank transfers with locks; tables with indexes (kill / power loss) | 300 / 300 each way | `bank_crash_test_...`, `table_crash_test_...` |
| Crash lab (worker killed, recovered in a new process) | 200 / 200 verified, recovery median ~12 ms | `crashlab_runs_2026-12-09.md` |
| SQL point lookups, 4 threads, after M9 | 68,000-77,000 / s, p99 154-180 µs | `m9_readonly_and_truncation_2026-12-09.md` |
| Same before M9 (every read fsynced) | 9,700-11,900 / s, p99 1.4-2.7 ms | same |
| SQL point lookup, 1 thread, fsync off | 6.8 µs | `sql_2026-12-09.md` |
| Selective join: index nested loop vs nested loop | 0.9 ms vs 737 ms | `sql_2026-12-09.md` |
| Inserts/s with 0 / 1 / 2 secondary indexes (fsync off) | 72k / 27k / 16k | `table_2026-12-09.md` |
| Log volume per B+ tree insert | ~7.2 KB | `recovery_2026-12-08.md` |
| Recovery of 71 MB of log, nothing flushed | 388 ms | `recovery_2026-12-08.md` |
| Buffer pool page accesses/s, 1 -> 2 threads | 22.6M -> 2.25M (one mutex) | `concurrency_2026-12-09.md` |
| Optimistic vs pessimistic crabbing, 4 threads | 1.9x / 3.8x / 2.4x faster | `concurrency_2026-12-09.md` |
| LRU vs LRU-2 during a scan (lookups needing disk, pool 18% of the tree) | 37.9% vs 21.6% | `flooding_2026-11-22.md` |
| Log after the first server start, before / after truncation | 1.59 GB / 76 bytes | `m9_readonly_and_truncation_2026-12-09.md` |
| Server memory | ~22 MB peak | measured in M10 |

Weak spots to state yourself before being asked: the engine does not scale with threads (one pool mutex); writes fsync
one commit at a time (no group commit); log records are large; HTTP throughput was not measured; the demo is not yet
deployed.

---

## 4. Stories (situation, what I did, result, lesson)

**1. The bug that hid for two milestones (M5).** *Situation:* a 4-thread crash test with power loss failed about 1-2
times in 100 under parallel stress, though the M3 runs had passed 1,000 / 1,000. *What I did:* added diagnostics
(which transaction count the contents match, first differing key), saved the crashed files aside, replayed recovery
deterministically and dumped the log. Two bugs: the log found at startup was trusted without an fsync (recovery could
write pages built on bytes a later power loss would remove), and undo order across losers (one loser's unfinished
operation undone physically after another's later operations were undone logically, so its before-image overwrote
them). *Result:* fsync at open; undo in two phases (all unfinished operations first). Deterministic regression tests,
then 1,000 / 1,000 again. *Lesson:* "1,000 passed" is evidence about those runs, not proof; I corrected the README to say
the M3 runs had not hit these bugs.

**2. The measurement that proved me wrong (M6).** The planner's index-row cost came from an M5 benchmark whose full scan
copied every row, making scans look 2.5x slower than in the executor. A benchmark timing both plans showed the planner
choosing the index at 20% of rows where a scan was 1.7x faster. I refit the constant from that run (0.08 -> 0.17): 10 / 10
choices right afterwards, and I state that this is in-sample.

**3. A data race I had rationalized (M7).** The buffer pool snapshot for the dashboard read page bytes without the page
latch; my comment said "a stale value is fine for a display". A test polling snapshots during inserts made TSan report a
data race: in C++ that is undefined behaviour, not a stale read. Waiting for the latch would invert the lock order and
could deadlock, so I try-latch and show the page as "busy".

**4. A security bug in one line (M7).** Behind a proxy I took the first `X-Forwarded-For` entry as the client's address.
That entry is whatever the client sends, so anyone could pick a new address per request and dodge the per-address
session limit. The last entry is the one the trusted proxy appended. Test: fifteen requests with fake first entries,
exactly ten accepted; checked against the old code (it fails).

**5. Ten seconds out of nowhere (M8).** A captured "already running" 409 came back as "cooling down". Timing the request
showed the POST itself took 10.0 s: `curl -X POST` sends no Content-Length, and the HTTP library read the body until its
10 s timeout. Browsers send `Content-Length: 0`, so the dashboard never saw it. Handlers that need no body now never read
one (0.4 ms); a raw-socket test fails on the old code.

**6. The biggest win was not doing work (M9).** The load test showed 625 KB/s of log during a read-only workload: every
autocommit SELECT wrote BEGIN and COMMIT and fsynced. Writing BEGIN lazily before a transaction's first change, and
committing transactions that wrote nothing without any I/O, raised point lookups from ~11,000 to ~70,000 per second and
cut p99 from ~2 ms to ~0.17 ms. Safe because a writer releases its locks only after its commit is durable.

**7. A test that tested nothing (M9).** The power-loss simulation cut the log at the "durable end" the engine reported. A
kill between recovery's truncation of a torn tail and its report left that value past the end of the file, and
`truncate` past the end *extends* a file with zeros, so the test passed while simulating nothing. It surfaced only when I
made the helper refuse that case; tracing every report in shared memory showed the exact window. Lesson: make tests
refuse impossible states instead of tolerating them.

**8. Choosing a host under a cost rule (M10).** I measured the needs (22 MB, 400 MB of disk at peak), read four official
pricing pages, and presented them; the owner chose a free VM over a free allowance that required a card with uncapped
billing. I documented the price of that choice: we run the VM, and Oracle may reclaim an idle free VM, so the rebuild is
scripted and nothing irreplaceable lives there.

---

## 5. Topic sheets

| Topic | Say first | Where to go deeper |
|---|---|---|
| Storage, buffer pool, LRU-K | pin counts, dirty pages, eviction; LRU-2 resists sequential flooding (measured) | `milestones/M1-summary.md` |
| B+ tree | splits, merges, leaf chain; byte keys compared with memcmp | M1, M5 |
| WAL and recovery | WAL rule at one write path; page LSNs; byte-range records + logical undo; CLRs; sharp checkpoints | M2, ADR 0007/0017/0019 |
| Latches and crabbing | latch vs lock; optimistic descent, pessimistic fallback; keep latches until OP_END | M3, ADR 0021/0022 |
| Transactions and locking | strict 2PL, intention locks, deadlock detection, three isolation levels; the observer-order bug | M4, ADR 0008/0024 |
| Tables, catalog, indexes | slotted pages, tombstones, undo by RID, unique-key locks, catalog in system tables | M5, ADR 0025-0028 |
| SQL and planner | parser, three-valued logic, statistics, cost model, Volcano, Halloween problem, differential testing | M6, ADR 0029-0031 |
| API and visitors | namespaces in the SQL layer, limits, SSE batching, crash lab as a separate process | M7, ADR 0032-0034 |
| Dashboard | one event stream, polled snapshots, d3-hierarchy layout, accessibility | M8, ADR 0035/0036 |
| Performance | read-only transactions, log truncation with a base LSN | M9, ADR 0037 |
| Deployment | two-stage image, Caddy, CI deploy with rollback, backups, idle-reclamation risk | M10, ADR 0038 |
| The whole system | requirements, capacity, failure modes, scaling path | `docs/SYSTEM_DESIGN.md` in miniDB |

---

## 6. Curveballs (honest answers)

- **"Why not just use SQLite?"** The goal was to understand and show how a database works inside, not to store data.
  SQLite would be the right choice for an application.
- **"Is it production-ready?"** No. It is correct under the failures I tested and it is measured, but it lacks MVCC,
  replication, a free-space map, group commit and authentication, and it does not scale with threads.
- **"What is the weakest part?"** Scalability: one buffer pool mutex makes two threads slower than one (measured). And the
  log records are large (about 7 KB per insert).
- **"What would you do next?"** A partitioned buffer pool, group commit, physiological log records, then MVCC.
- **"Did you write all of it?"** Answer truthfully, in your own words, about how the work was done and what you can
  explain line by line. The walkthroughs in this folder exist so that you can.
- **"How do you know your recovery is correct?"** Randomized kills and simulated power losses with exact checks
  (committed present, uncommitted absent, indexes consistent), deterministic tests for every bug found, sanitizers in CI,
  and mutation checks that the tests fail when the fix is removed.
- **"Why C++?"** Control over memory layout (pages are structs over raw bytes), no garbage collector pauses, and it is what
  most production database engines are written in.

---

## 7. What I would do differently
- Write the crash-test harness's "impossible state" checks from day one (story 7).
- Measure with both alternatives side by side before trusting a constant (story 2).
- Treat "fine for a display" races as races (story 3): run TSan on every new reader of shared state.
- Design the log format with a base LSN from the start; adding it later needed test helpers to be rewritten.
