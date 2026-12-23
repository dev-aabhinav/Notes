# `bench/m8/backfill.py`

## What this file is for
It measures **backfill time and correctness**, and **crash safety on real
data**, in two scratch databases on the same server. It never touches the
live `warehouse`.

**Plain English.**
- **Backfill:** give a new clerk an empty register and the guard's whole
  logbook. Time how long it takes to copy, one day per sitting. Check every
  line against the logbook, then make them copy it all again: nothing new
  should be written.
- **Crash test:** pull the clerk's chair away at four different moments
  while they are writing a page. Each time, check the register is exactly as
  before: no half page, and the bookmark not moved. Then let them finish and
  check the page.

```mermaid
flowchart TD
    subgraph B[warehouse_bench]
        B1[drop + create + migrate] --> B2[backfill day by day<br/>run_pipeline backfill=True, timed]
        B2 --> B3[reconcile vs Keycloak]
        B3 --> B4[backfill again → 0 inserted]
    end
    subgraph C[warehouse_crash]
        C1[drop + create + migrate] --> C2[extract once, incremental]
        C2 --> C3[for each checkpoint:<br/>child loads, os._exit 9 at it]
        C3 --> C4[state unchanged?<br/>rows, keys, watermarks, staging]
        C4 --> C3
        C3 --> C5[load normally, load again,<br/>reconcile the extracted window]
    end
```

## Concepts (first time they appear)
- **Scratch database.** `CREATE DATABASE warehouse_bench` on the same
  PostgreSQL server: a full copy of the schema, isolated from live data.
  `DROP DATABASE ... WITH (FORCE)` ends leftover connections first.
- **Checkpoint fault injection.** `run_load` calls `fault(name)` at four
  points:
  1. `partitions_created`;
  2. `staged` (rows copied into the temporary staging table);
  3. `upserted` (rows written to the fact table, **watermark not yet
     moved**, which is "between load and watermark update");
  4. `watermark_moved` (just before COMMIT).
  The child process (`tests/integration/crash_child.py`) calls
  `os._exit(9)` at the chosen point. There is no exception, no `finally`
  and no rollback from Python. PostgreSQL sees the connection drop and
  discards the open transaction.

## Block by block
- `fresh_database(name)`: drop, create, migrate.
- `days(start, end)`: splits the range at UTC midnights, so each backfill run
  is one day.
- `backfill_pass(...)`: one `run_pipeline(..., backfill=True)` per day.
  - Backfill mode ignores the watermark and never moves it backwards.
  - It prints per-run seconds, counts and step times, then a total with
    events per second.
- `state(conn)`: the four facts a crash must not change:
  - fact rows;
  - distinct keys;
  - watermarks (as JSON);
  - whether a staging table survived.
- `crash_test(...)`:
  - Extracts once in **incremental** mode, so there is a watermark to
    protect. With no watermark stored, the window starts at the 24-hour
    initial lookback, so the reconcile uses the window actually extracted.
    (The first version reconciled a narrower window. I caught that when
    reading the output and fixed it.)
  - Then, for each checkpoint, a child process plus a state comparison.
  - Then a normal load, a second load (all unchanged), and a reconcile.
- `main`: runs everything and prints `RESULT: OK` only if:
  - the reconcile passed;
  - the second backfill inserted 0;
  - fact rows equal distinct keys;
  - the second pass's unchanged count equals the first pass's inserts;
  - every crash kept nothing.

## Results (3 runs, 2026-12-23 12:42–12:43 UTC, before the session)
- Backfill of 11,805 events (5 UTC days, one of them empty) into an empty
  database: 2.31–2.56 s, about 4,600–5,100 events/s.
- The same backfill again: 0 inserted, 11,805 unchanged, 2.23–2.35 s.
- Reconcile: 0 duplicates, 0 missing, 0 extra.
- Crash test on 6,586 real events:
  - each of the 4 kills exited with code 9 and kept nothing (0 rows, no
    watermark, no staging table);
  - the following load inserted 6,586, and one more load left 6,586
    unchanged;
  - the reconcile was OK.

## What would break if removed
The crash claim would rest only on the M4 tests with small hand-made
batches. This file shows the same guarantees with thousands of real events
from Keycloak.
