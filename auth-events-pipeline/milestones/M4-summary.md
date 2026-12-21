# M4 summary: idempotent PostgreSQL load, atomic watermark, crash safety

Date: 2026-12-21. All data is synthetic (simulator output).

## What was built and why
- **`fact_auth_events`** (migration 003): range-partitioned by UTC day
  (`fact_auth_events_pYYYYMMDD`), default partition as a safety net, PK
  `(event_date, event_key)`, CHECK that the date matches the time, 4 indexes
  for time, type and the M7 suspicious-activity queries.
- **Partition management** (`partitions.py`): the load creates the days it
  needs, under an advisory lock.
- **Idempotent load** (`load.py`, ADR 0022): COPY into a temp staging table,
  then `INSERT … ON CONFLICT DO UPDATE … WHERE content IS DISTINCT FROM`. New →
  insert, changed → update, identical → nothing. Counts inserted / updated /
  unchanged exactly.
- **Atomic watermark** (`commit_load`, ADR 0023): partitions, rows and both
  watermarks in ONE transaction.
- **Run tracking** (`pipeline_runs`, `runs.py`): status, attempt, counts,
  watermarks, step timings, error; written outside the load transaction so
  failures are recorded.
- **Orchestration + CLI** (`run_pipeline.py`): `python -m pipeline run` and
  `load`.
- **Crash tests**: fault injection at 4 checkpoints, a killed child process at
  2, a per-stream commit regression test; plus 12 idempotency/late-data tests.
- **Docs**: ADR 0022 (upsert policy), ADR 0023 (transactions), new
  `IDEMPOTENCY_AND_LATE_DATA.md`, data model, architecture, notes on ADRs
  0018/0019.

```mermaid
flowchart LR
    RAW[(raw_events)] --> T[transform + validate]
    T --> TX
    subgraph TX [one transaction]
        P[day partitions] --> S[COPY → temp staging]
        S --> U[upsert IS DISTINCT FROM]
        U --> W[watermark GREATEST]
    end
    TX --> F[(fact_auth_events<br/>one partition per day)]
    TX --> ST[(pipeline_state)]
    R[(pipeline_runs)] -.status, counts.- TX
```

## Problems hit and how they were solved
1. **"Committed" blocks were savepoints (a real bug since M2).** I tested the
   transaction assumption with a probe before building on it. psycopg's
   default non-autocommit mode turned every `conn.transaction()` after a first
   SELECT into a savepoint; nothing committed until the connection closed. So
   an admin-stream failure would have discarded the user pages despite the
   docs. Fix: `autocommit=True` + explicit transaction blocks, a regression test
   checked from a second session, and corrections in ADRs 0018/0019 and the M2
   notes. No data was affected (nothing was scheduled yet).
2. **`RETURNING (xmax = 0)` is rejected on partitioned tables.** The popular
   trick to tell inserts from updates fails with "cannot retrieve a system
   column in this context". Replaced by counting existing keys before the
   upsert in the same transaction: exact, and documented behaviour only.
3. **A wrong test, not wrong code.** My first run-pipeline test expected the
   next run to re-read events at 10:32, but the next window starts at 10:35.
   The code was right; I moved the test events into the overlap.
4. **Docker daemon down after the date change** (stale PID file). The stack
   was down 09:05–09:37, which is why one real run read 0 events. It's
   recorded in the bench notes instead of being hidden.
5. **Recorded the wrong Python version** in the M3 bench notes (3.12; the
   local venv is 3.13, CI uses 3.12). Corrected in its own commit.

## Verified results (2026-12-21, 4 vCPU / 15 GiB, Docker 29.9.3)
| Check | Result |
|---|---|
| `ruff`, `ruff format --check`, `mypy` strict (27 files) | pass |
| Unit tests | 184 passed (4 new) |
| Integration tests | 43 passed (19 new) |
| Mutation check: rows and watermark split into two transactions | the 2 `watermark_moved` crash tests fail (as they must) |
| GitHub Actions CI on `e78cafe` | success (run 50773682571) |
| Mermaid diagrams in project docs | 16 of 16 render |
| Real: first run | 1,888 extracted and inserted |
| Real: same run loaded again | 0 inserted, 1,888 unchanged |
| Real: consecutive runs 09:36–41 then 09:41–46 | 337 inserted; then 263 inserted + 337 unchanged |
| Real: totals | 3,970 rows = 3,970 distinct keys; default partition 0 rows |

Saved in the project repo: `bench/results/2026-12-21-m4-load-cli/`.
Functional checks only; no performance claims.

## Key decisions and trade-offs
| Decision | Why | Cost |
|---|---|---|
| Update only when content differs | Replays can fix rows; overlap re-reads write nothing | A comparison over ~15 columns per conflict |
| `INSERT … ON CONFLICT`, not `MERGE` | Safe under concurrent inserts of the same key | Two code paths later (BigQuery uses MERGE in M6) |
| Rows + watermark in one transaction | No state where the bookmark is ahead of the data | Long transactions would hold locks (fine at this size) |
| Run status outside the load transaction | Failures are recorded even though the load rolled back | Two places to keep consistent |
| Day partitions created by the load | No separate job needed; default partition as safety net | Partition creation inside the load (locked, idempotent) |
| `username` never erased by a later read | Deleted users keep their history readable | Name is "last known", not "current" |

## How to run it
```bash
set -a; . ./.env; set +a
export KEYCLOAK_URL=http://localhost:8080 WAREHOUSE_HOST=localhost WAREHOUSE_PORT=5433
python -m pipeline migrate
python -m pipeline run --run-id try-1
python -m pipeline load --run-id try-1      # again: 0 inserted, all unchanged
pytest && pytest -m integration
```

## 10 interview questions with model answers
1. **How is your load idempotent?** Every event has a stable key. The load
   stages rows and upserts on `(event_date, event_key)`; the same event loaded
   again matches the existing row. Tested: loading a run twice gives 0
   inserted, all unchanged, and the table is byte-for-byte the same.
2. **`DO NOTHING` or `DO UPDATE`?** `DO UPDATE … WHERE content IS DISTINCT FROM`.
   `DO NOTHING` can't fix rows after a transform fix; unconditional `DO UPDATE`
   rewrites every overlap row, bloating the table. Mine updates only real
   changes.
3. **How do you make sure the watermark never gets ahead of the data?** The
   rows and the watermark update are in one transaction. A crash anywhere
   before COMMIT discards both; the next run re-reads the window.
4. **How did you test that?** Fault injection at four points inside the load,
   plus a child process killed with `os._exit` mid-transaction. After each,
   no rows, unmoved watermark, no staging table, and a rerun completes. And I
   broke the code on purpose to check the tests fail.
5. **Tell me about a bug you found.** My driver was in non-autocommit mode,
   so my "committed per stream" blocks were savepoints inside one implicit
   transaction. I found it by testing the assumption with a five-line probe,
   switched to autocommit with explicit transaction blocks, and added a
   regression test that checks from a second session.
6. **Why partition by day, and how are partitions created?** Date-range queries
   read only those days, and retention is dropping a partition. The load creates
   missing day partitions in its transaction, under an advisory lock so two
   loads can't race; a default partition catches anything unexpected.
7. **Why must the primary key include `event_date`?** PostgreSQL enforces
   uniqueness per partition, so unique keys on partitioned tables must contain
   the partition column. It's safe because the date is derived from the
   immutable event time, enforced by a CHECK.
8. **How do you count inserts vs updates?** Count staged keys that already
   exist before the upsert; RETURNING gives rows written. The `xmax = 0` trick
   isn't allowed on partitioned tables; I hit that error.
9. **What happens with late events?** Up to the 10-minute overlap, the next run
   finds them and upserts them into their own (possibly previous) day. Later
   than that, a backfill does; the daily reconciliation comes in M5.
10. **How do you know what each run did?** `pipeline_runs`: status, attempt,
    events extracted, inserted / updated / unchanged / quarantined, watermarks,
    step timings, error. Written outside the load transaction so failures
    survive the rollback.

## 5 teach-back questions for you (answer in chat)
1. The process dies right after the upsert, before the watermark update. What
   is in `fact_auth_events` and `pipeline_state` afterwards, and what does the
   next run do?
2. Why does the upsert have a `WHERE … IS DISTINCT FROM` clause? What would
   PostgreSQL do on every overlap re-read without it?
3. Explain what went wrong with `conn.transaction()` before M4, in your own
   words, and how `autocommit=True` fixes it.
4. Run B's window overlaps run A's. Walk through how one event read by both
   ends up as exactly one row, and how it is counted in each run.
5. Why is `fail_run` written outside the load's transaction? What would be lost
   if it were inside?
