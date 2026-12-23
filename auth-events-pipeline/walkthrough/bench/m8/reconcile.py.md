# `bench/m8/reconcile.py`

## What this file is for
It compares a warehouse database with Keycloak **event by event**, for each
stream and UTC day:

| Column | Meaning |
|---|---|
| keycloak | events Keycloak stored in the time range |
| loaded | of those, rows in `fact_auth_events` |
| quarantined | of those, events in `quarantine_events` |
| duplicates | extra copies of a key in the fact table (must be 0) |
| missing | Keycloak events neither loaded nor quarantined (must be 0) |
| extra | fact rows Keycloak doesn't have (must be 0) |

It exits 1 on any duplicate, missing or extra event. M8 uses it everywhere:
on the live warehouse, on the backfill database, on the crash database, and
before and after the late-data repair.

**Plain English.** The inspector puts the guard's logbook next to the
clerk's register and ticks off every line: copied once, put in the "check
later" tray, or not there.

## Block by block
- **`KEYCLOAK_EVENTS`** returns `user:<id>` or `admin:<id>` (the same shape
  as the pipeline's event keys) and the UTC day, for both event tables, joined
  to `realm` to filter by name.
- **The range.** `--until` defaults to the lowest watermark: events after it
  aren't due yet, and counting them as missing would be a false alarm.
  `--since` defaults to the beginning.
- **Sets, not counts.** Equal totals could hide one missing event and one
  extra. Comparing key sets catches both.
- **duplicates** = Σ(copies − 1) over loaded keys. The primary key is
  `(event_date, event_key)`, so a duplicate would need the same key on two
  days. This checks that too.
- **quarantined** counts distinct keys. One bad event re-read by two
  overlapping runs makes two quarantine rows but is still one event.

## Results it produced (M8)
- Live warehouse before the session: 11,805 of 11,805 events, 0 duplicates,
  0 missing, 0 extra.
- Backfill database (3 runs) and crash database: OK every time.
- See `bench/results/2026-12-23-m8-measurements/`.

## What would break if removed
"No loss, no duplicates" would rest only on the pipeline's own counters,
which a bug in the pipeline could also get wrong.
