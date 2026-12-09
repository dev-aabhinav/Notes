# M9 summary: performance (read-only transactions, log truncation)

## What was built and why
Two problems measured in M7 and M8, both blocking a public deployment:
1. **Every SELECT waited for the disk.** Autocommit wrote BEGIN and COMMIT and fsynced, even for a transaction that
   changed nothing: about 11,000 point lookups per second with 4 threads, p99 around 2 ms.
2. **The log never shrank.** 1.59 GB after creating the demo data, growing with every write.

Scope (your choice): read-only transactions + log truncation, plus `docs/BENCHMARKS.md`. The scalable buffer pool,
smaller log records and group commit were left out.

```mermaid
flowchart TD
    subgraph RO["Read-only transactions"]
        B["Begin: nothing written"] --> W{"first write?"}
        W -->|"yes"| LB["log manager writes BEGIN, then the record (one critical section)"]
        W -->|"never"| C0["Commit: no record, no fsync, release locks"]
    end
    subgraph TR["Truncation at a quiet checkpoint"]
        CK["checkpoint: latch held, pages flushed, list of running txns empty"] --> M["master record -> checkpoint"]
        M --> T["write .tmp (header base = checkpoint LSN + the record), fsync"]
        T --> R["rename over .wal, fsync directory"]
        R --> N["new records continue at the same LSNs"]
    end
```

- **Engine:** lazy BEGIN; commit/abort without records for transactions that wrote nothing; checkpoints list only
  transactions with records; log format version 2 with a base LSN; `RestartAt`; recovery takes the next transaction
  id from any checkpoint it scans; version 1 logs still read (ADR 0037).
- **Server:** a background checkpointer (every 8 MB of log); seeding checkpoints as it goes.
- **Tests:** 9 new engine tests (read-only behaviour, truncation, a crash at each step of truncation, old-format logs,
  transaction ids), 1 server test; power-loss simulation rewritten to work in LSNs.
- **Docs:** ADR 0037, `docs/BENCHMARKS.md` (every result with its command, what is superseded, what is not measured).

## Verified results
| Check | Result | Source |
|---|---|---|
| C++ tests in Release, ASan+UBSan, TSan | 262 / 262 in each | local; CI |
| Crash campaign after M9 (4-thread tree test, bank, tables, crash lab) | 1,000 + 1,000 (432 torn tails); 300 x 4; 200 crash-lab runs: all passed | `bench/results/crash_campaign_m9_2026-12-09.md` |
| Log writes for 20 read-only SELECTs | before 20 fsyncs + 40 records; after **none** | `bench/results/m9_readonly_and_truncation_2026-12-09.md` |
| Point lookups, 4 threads, 3 runs of 5 s | before 9,704-11,909/s, after **67,995-76,805/s** | same |
| Median / p99 latency | before 125-243 µs / 1.4-2.7 ms; after **45-51 µs / 154-180 µs** | same |
| Log after the first server start | before 1.59 GB; after **76 bytes** | same |
| Peak log size during the first start | before 1.59 GB; after **~385 MB** | same |
| Bugs re-introduced to check the new tests catch them | 4 / 4 caught (one only after its test was fixed to observe it) | see below |

Shared cloud VM (4 vCPUs, KVM). "Before" and "after" were measured the same day, same scripts.

## Problems found and fixed
| Problem | How it was found | Fix |
|---|---|---|
| **A hidden race in the crash tests' power-loss simulation, since M2**: a kill between recovery's `ftruncate` of a torn tail and its report of the new durable end left the test believing in bytes that no longer existed; the old helper then "cut" past the end of the file, which *extends* it with zeros, so the test passed while simulating nothing | the M9 helper started refusing a durable end past the file's end; 3 of 8 runs failed; shared-memory tracing of every report pinned the moment | the log manager reports the new durable end before shrinking the file; 8 of 8 then passed |
| Crash tests treated log file sizes as LSNs (no longer true after truncation) | reading every use of the log file while designing truncation | `SimulatePowerLoss` and `FileOffsetOf` / `EndLsnOf` helpers |
| A full scan of a truncated log could reuse transaction ids | design review of recovery | any scanned checkpoint supplies the next id; test deletes the master record, checked by mutation |
| My first read-only tests hung: an open SERIALIZABLE reader of a table blocked a writer of it on the same thread | the test run timed out | readers use a separate table |
| My `.tmp` cleanup test could not fail (the next checkpoint overwrote the file anyway) | mutation check: the test passed without the cleanup | check right after opening the log alone |
| Seeding's log still peaks at ~385 MB | the new peak sampler | **not fixed**: one index build is one transaction; smaller log records would fix it |

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| Detect read-only transactions automatically (no `BEGIN READ ONLY`) | Nothing to learn for users; a transaction that reads first and writes later still logs BEGIN at its first write. |
| Truncate only at quiet checkpoints | Simple and safe; a long transaction postpones truncation until it ends (visitors' are bounded at 60 s idle). |
| One file with a base LSN, not log segments | Little code; rewriting the file costs one checkpoint record, but a busy system with never-quiet moments would need segments. |
| LSNs never restart | Page LSNs on disk stay comparable; LSNs are 64-bit, so they never run out. |
| Read old (version 1) logs, write version 2 | Existing databases open without a migration step. |
| Checkpoint every 8 MB of log | Bounded log; a short write pause per checkpoint (not measured yet). |

## How to run it
```bash
ctest --test-dir build
./build/unit_tests --gtest_filter='TxnLogging*'
bench/loadtest.sh build /tmp 3
bench/server_startup.sh build /tmp 3
```

## 10 interview questions (with model answers)

**1. Why did a SELECT cost an fsync, and why is it safe not to?**
Every transaction wrote BEGIN and COMMIT, and commit forces the log to disk. A transaction that changed nothing has
nothing to make durable and nothing for recovery to redo or undo. What it read was committed durably, because a
writer keeps its locks until after its commit fsync. So BEGIN is now written only before a transaction's first real
change, and a transaction without records commits without any I/O.

**2. What changed in the numbers?**
Point lookups with 4 threads went from about 11,000 to about 70,000 per second; p99 from about 2 ms to under 0.2 ms;
20 SELECTs went from 20 fsyncs to none. Same machine, same day, same scripts, before and after.

**3. When can you throw away the head of a write-ahead log?**
When no record before some point can be needed: no redo (every change up to there is on disk) and no undo (no
transaction with records before it is still running). A sharp checkpoint taken with writers held off and an empty
list of running transactions is exactly such a point.

**4. How do you truncate without breaking LSNs?**
LSNs keep growing; the file header stores the base LSN of its first record, and offsets are computed from it. Data
pages store LSNs of changes already applied; if LSNs restarted, new records would look older than those changes and
redo would skip them.

**5. How is the switch to the new log crash-safe?**
The new log is written to a temporary file and fsynced, renamed over the old one (atomic), and the directory is
fsynced. The master record already points at the checkpoint, which is the first record of the new log and still
present in the old one. A crash before the rename finds the old log (and deletes the leftover), after it the new one.
Tests kill the process at both points.

**6. Tell me about a bug hiding in your tests.**
The power-loss simulation cut the log at the "durable end" the engine reported. A kill between recovery's truncation of
a torn tail and its report left that value past the end of the file, and `truncate` past the end extends a file with
zeros, so the test kept passing while simulating nothing. It surfaced only when I made the helper refuse that case
for M9; tracing every report in shared memory showed the exact window, and the engine now reports before shrinking.

**7. Why must transaction ids never be reused, and how did truncation threaten that?**
Ids are stored in row tombstones on data pages; a new transaction with an old id could treat an old deletion as its
own. Recovery used to find the highest id in the log, but a truncated log may contain none. Every checkpoint record
carries the next id, and recovery now takes it from any checkpoint it scans.

**8. What still limits the log's size?**
One large transaction: building an index over 50,000 rows logs about 350 MB and cannot be truncated until it
commits, because the records may be needed to undo it. Smaller per-slot log records would shrink that about 100x.

**9. Why truncate only at quiet checkpoints instead of up to the oldest running transaction?**
Cutting in the middle needs either copying the tail, which costs the same as my rewrite but has more cases, or punching
holes in the file, which is Linux-specific. Quiet moments are frequent when transactions are short; a segmented log is
the real fix for systems that are never quiet.

**10. How do you make sure a performance change did not break durability?**
New unit tests for each property, mutation checks that the tests fail without the change, the full suite under ASan,
UBSan and TSan, and the whole crash campaign again: thousands of random kills and simulated power losses with exact
checks after every recovery.

## 5 teach-back questions for you
1. Walk through `UPDATE t SET v = 1 WHERE id = 3` inside `BEGIN ... COMMIT` after a `SELECT`: which records are written,
   in which order, with which `prev_lsn`, and when is the fsync?
2. The log's base is 25,080,176 and the file is 150,168 bytes. What is the LSN just past the end, and at which file
   offset is LSN 25,100,000?
3. List every moment during `RestartAt` at which a crash could happen, and what the next open finds in each case.
4. Why is the checkpoint latch essential for truncation? Construct a schedule that loses a committed change if
   truncation happened without it.
5. Explain the hidden test race: which two lines in `TruncateTo` were in the wrong order, and why did the old test still pass?
