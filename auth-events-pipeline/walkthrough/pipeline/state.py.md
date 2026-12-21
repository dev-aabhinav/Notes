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
