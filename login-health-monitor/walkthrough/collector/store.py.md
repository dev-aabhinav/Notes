# `collector/store.py` and `collector/schema.sql`

## What these files are for
Save counts so that nothing is lost and nothing is counted twice. **Hostel:** the clerk ticks each register entry as it is counted, so reading the same page again changes nothing.

## The tables
- **`event_counts`**: the primary key is every column except `count`, so each combination has exactly one row.
- `NOT NULL` with `''` for unknown: a primary key cannot contain NULL.
- **`seen_events`**: IDs already counted.
- **`collector_state`**: the bookmark for each stream.
- `CREATE TABLE IF NOT EXISTS`: safe to run at every start.

## `save`, the most important function in M1

**`with conn.transaction():`**: everything inside succeeds together or not at all.

**Step 1: which events are new?**
- `unnest(%s::text[], ...)` sends all IDs in one statement instead of one per event.
- `ON CONFLICT DO NOTHING` skips known IDs.
- `RETURNING event_id` lists only the rows really inserted, so those are the new events.

**Step 2: add the counts.** `ON CONFLICT ... DO UPDATE SET count = old.count + EXCLUDED.count` is an "upsert": insert the row, or add to it if it exists. `EXCLUDED` is the row we tried to insert.

**Step 3: move the bookmark. Step 4: delete IDs older than a day.**

## What if it crashes?

| Crash happens | Result |
|---|---|
| Before the transaction | Nothing changed; the same range is read again |
| During it | PostgreSQL undoes everything; the same range is read again |
| After it | All saved; the overlap brings known IDs, which are skipped |

*If the bookmark were saved separately, before the counts*, a crash in between would lose those events for good.

**`%s` placeholders, never f-strings:** values travel separately from the SQL, so a hostile user name cannot change the query (SQL injection).
