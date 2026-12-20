# `pipeline/window.py`

## What this file is for
Decides **which time window a run reads**, from the run's interval, the
watermark and the overlap. Pure functions: no database, no network, no clock.

**Analogy.** The clerk's rule: "Start from my bookmark, or from where this
shift's pages start, whichever is earlier. Then go back 10 more minutes in
case the guard wrote something late. Read up to the end of this shift."

```mermaid
flowchart LR
    W[watermark 10:30] --> M["min(watermark, interval_start)"]
    I["interval [10:30, 10:45)"] --> M
    M --> O["minus overlap 10 min"]
    O --> R["window [10:20, 10:45)"]
```

## Concepts
- **Half-open interval `[start, end)`**: start included, end excluded.
  Consecutive intervals `[10:30, 10:45)`, `[10:45, 11:00)` touch without
  overlapping or leaving a gap: every instant belongs to exactly one.
- **Epoch milliseconds**: Keycloak's time format, milliseconds since
  1970-01-01T00:00:00Z.
- **Timezone-aware vs naive datetime**: Python's `datetime` may or may not carry
  a time zone. Naive ones are ambiguous ("10:45 where?"). We accept only aware
  UTC values and fail loudly otherwise.
- **Data interval** (Airflow, M5): the `[start, end)` a scheduled run is
  responsible for. This module is written so that `interval_start/end` can be
  exactly Airflow's data interval.

## Block by block
- **Module docstring**: the four situations (normal, after failures, backfill,
  first run). That docstring is the spec; the tests mirror it one to one.
- **`ExtractWindow`** (frozen dataclass): `start`, `end`, and `start_ms`/`end_ms`
  properties, so the conversion to Keycloak's format happens in one place.
- **`_require_utc`**: rejects naive datetimes **and** aware non-UTC ones (an IST
  time `+05:30` is a valid instant, but accepting mixed offsets invites mistakes
  when printing and comparing; we normalise at the edges instead).
- **`to_epoch_ms`**: `(value - epoch) // timedelta(milliseconds=1)`. Integer
  arithmetic on `timedelta` is exact. `value.timestamp() * 1000` uses floating
  point and can be off by one millisecond, and one millisecond matters when
  bounds are inclusive.
- **`from_epoch_ms`**: the inverse.
- **`compute_window(interval_start, interval_end, watermark, overlap,
  initial_lookback=None)`**:
  1. Validate: UTC, non-empty interval, non-negative overlap.
  2. `base = interval_start`.
  3. With a watermark: `base = min(watermark, interval_start)`.
     - Watermark older than the interval (runs failed) → start at the watermark:
       **self-healing**, the gap is read now.
     - Watermark newer (a backfill of an old interval) → start at the interval:
       the backfill reads its own period, not "everything since the bookmark".
  4. No watermark and a lookback given → `min(interval_start, interval_end -
     lookback)`: the very first run loads recent history once.
  5. Return `[base - overlap, interval_end)`.

## Edge cases and tests (`tests/unit/test_window.py`)
| Case | Test |
|---|---|
| Normal run: `[10:20, 10:45)` | `test_normal_run_reads_its_interval_plus_the_overlap` |
| Stale watermark widens the window | `test_after_a_failed_run_the_window_starts_at_the_older_watermark` |
| Newer watermark ignored for an old interval | `test_backfill_of_an_old_interval_ignores_a_newer_watermark` |
| First run with lookback / without | two tests |
| Overlap 0 allowed | `test_zero_overlap_is_allowed` |
| Naive, non-UTC, empty, reversed, negative overlap | `test_invalid_inputs_are_rejected` (6 cases) |
| Millisecond conversion exact both ways | `test_epoch_ms_round_trip_is_exact` |

## What would break if we removed...
- **`min(watermark, interval_start)`** (using only the interval): after an
  outage the missed intervals stay missing until someone notices.
- **`- overlap`**: events committed just after a run read its window are lost.
- **The UTC checks**: a naive local time could shift a window by hours,
  silently skipping or re-reading data.
