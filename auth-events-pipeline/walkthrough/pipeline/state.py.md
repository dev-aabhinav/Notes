# `pipeline/state.py`

## What this file is for
Reads and moves the **watermark**, the clerk's bookmark, per stream.

**Analogy.** The bookmark can only be moved forward, and only by the person who
has finished copying the pages into the master register, in the same motion.
If they drop everything halfway, the bookmark stays where it was.

## Concepts
- **Upsert**: insert a row, or update it if the key already exists. PostgreSQL
  syntax: `INSERT ... ON CONFLICT (key) DO UPDATE SET ...`. `EXCLUDED` refers to
  the row you tried to insert.
- **`GREATEST(a, b)`**: the larger value.
- **`RETURNING`**: an `INSERT`/`UPDATE` can return the resulting row, saving a
  separate `SELECT` (and avoiding a race between the write and the read).
- **Atomicity**: inside one transaction, either all changes are saved
  (`COMMIT`) or none (`ROLLBACK`, also what happens if the process dies).

## Block by block
- **Module docstring**: these functions **never commit**. The caller owns the
  transaction because in M4 the load will do: `BEGIN; insert rows;
  advance_watermark; COMMIT`. If the process dies anywhere before `COMMIT`,
  PostgreSQL discards both. There's no moment where rows are saved and the
  bookmark isn't, or vice versa.
- **`get_watermark(conn, stream)`**: `SELECT watermark ... WHERE stream = %s`.
  `%s` is a **query parameter**: psycopg sends the value separately from the SQL
  text, so a value can never be interpreted as SQL (no SQL injection, no quoting
  bugs). Converts the result to UTC: PostgreSQL returns `timestamptz` in the
  *session's* time zone, which may not be UTC, and `window.py` rejects non-UTC
  values.
- **`advance_watermark(conn, stream, new, run_id)`**:
  ```sql
  INSERT INTO pipeline_state AS s (stream, watermark, updated_by_run)
  VALUES (%s, %s, %s)
  ON CONFLICT (stream) DO UPDATE
      SET watermark = GREATEST(s.watermark, EXCLUDED.watermark), ...
  RETURNING watermark
  ```
  First time: inserts. Later: keeps the larger of old and new. A backfill
  loading last Tuesday calls this with Tuesday's window end; `GREATEST` keeps
  today's value. `updated_at`/`updated_by_run` still change, which records that
  the backfill touched it.

## Tests (integration, `test_extract_pipeline.py`)
| Case | Test |
|---|---|
| Insert, refuse to move back, move forward | `test_watermark_only_moves_forward` |
| An exception inside the transaction rolls the update back | `test_watermark_update_rolls_back_with_its_transaction` |
| A scheduled run's window starts at watermark − overlap | `test_scheduled_run_reads_from_watermark_minus_overlap` |

## What would break if we removed...
- **`GREATEST`**: one backfill resets the bookmark to the past; the next
  scheduled run re-reads days of data (correct thanks to dedupe, but slow, and
  bounded by Keycloak's 7-day expiry).
- **Committing inside these functions**: the bookmark could be saved while the
  rows' transaction later fails: the exact data-loss scenario the design avoids.
- **`.astimezone(UTC)`**: with a non-UTC session time zone, `compute_window`
  raises ValueError on every run.

## M4 update
With autocommit connections (ADR 0023), "never commits" means "never opens or
commits a transaction itself": `advance_watermark` must be called inside the
caller's `with conn.transaction():` block, which is exactly what
`load.commit_load` does (rows + watermark, one transaction). Called outside a
block, the single statement would commit on its own.


## M5 change: the watermark never moves across a gap (2026-12-23, ADR 0025)
**What happened.** On the first `docker compose up` with Airflow, the daily
maintenance DAG reconciled Dec 22 as a backfill, window
`[Dec 21 23:50, Dec 23 00:00)`, while the watermark was still at Dec 21 09:46.
`GREATEST(Dec 21 09:46, Dec 23 00:00)` moved the bookmark to Dec 23 00:00. The
14 hours in between were never loaded, and the next scheduled run would have
started after them. A backfill later found 866 events in that hole.

**Analogy.** The clerk copied *Friday's* pages and moved the bookmark to the
end of Friday, although Thursday afternoon was never copied. Now the rule is:
you may only move the bookmark if the pages you copied start at or before
where it sits.

**New signature.** `advance_watermark(conn, stream, window, run_id)` takes the
whole `ExtractWindow`, because it needs the window's start, not only its end.

**The SQL.**
```sql
INSERT INTO pipeline_state AS s (stream, watermark, updated_by_run)
VALUES (%(stream)s, %(end)s, %(run_id)s)
ON CONFLICT (stream) DO UPDATE
    SET watermark = EXCLUDED.watermark, updated_at = now(),
        updated_by_run = EXCLUDED.updated_by_run
  WHERE EXCLUDED.watermark > s.watermark   -- rule 1: forward only
    AND %(start)s <= s.watermark           -- rule 2: no gap
RETURNING watermark
```
- **`ON CONFLICT ... DO UPDATE ... WHERE`** (first time here). The update
  happens only if the condition holds. If it doesn't, nothing changes and
  `RETURNING` gives **no row**. The function then reads the current value
  with `get_watermark` and returns it.
- `GREATEST` is gone: rule 1 (`>`) does its job, and also means
  `updated_by_run` only changes when the value really moves. Before, a
  backfill that kept the value still overwrote `updated_by_run`, which was
  misleading.
- **Why scheduled runs always pass rule 2:** their window starts at
  `min(watermark, interval_start) - overlap`, which is ≤ the watermark.
- **No row yet** (very first load): the `INSERT` path sets it.

**Tests.**
- `test_watermark_only_moves_forward` (updated: windows, and checks
  `updated_by_run`).
- `test_watermark_never_jumps_over_a_gap` (new). **Mutation-tested:** with the
  rule-2 line removed, it fails.
- `test_backfill_step_does_not_jump_the_watermark_over_a_gap` (through the
  task bodies).

**What would break if rule 2 were removed:** any backfill or reconciliation
of a range after the watermark would silently erase the record of everything
unloaded before it.
