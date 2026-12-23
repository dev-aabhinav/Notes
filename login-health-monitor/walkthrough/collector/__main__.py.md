# `collector/__main__.py`

## What this file is for
The loop that ties the parts together. Python runs `__main__.py` for `python -m collector`.

## Block by block

**Constants**
- `POLL_EVERY` 30 s: well inside a 5-minute bucket.
- `OVERLAP` 2 min: how late an event may be saved and still be counted.
- `LONGEST_WINDOW` 1 h: the catch-up step.
- `FIRST_RUN_LOOKBACK` 12 h: with no bookmark yet, start here.

**`STREAMS`**: user and admin events differ only in API path and parser, so a small table replaces duplicated code.

**`collect`**: repeats read and save until it reaches `now`. Each step is saved, so a crash during a long catch-up loses only the current step.

**`main`**
- `os.environ["..."]` fails at once if a setting is missing. `os.environ.get` would return None and fail somewhere confusing later.
- `autocommit=True` sounds unsafe, but `conn.transaction()` still groups the important statements. Without it, psycopg opens a transaction at the first query and keeps it open until the end.
- **A new database connection each round:** after a database restart an old connection is dead. Reconnecting every 30 seconds costs almost nothing and needs no repair logic.
- `except (httpx.HTTPError, psycopg.Error)`: network and database trouble is expected, so log it and retry. A programming mistake is not caught, so it crashes loudly.
- `sleep(POLL_EVERY - elapsed)`: rounds start every 30 s, not 30 s plus the work.

## Weakness to know about
If it hangs or keeps failing, only the log shows it. M2 adds metrics and M3 adds the alert.

## Added in M2: metrics
- **`start_http_server(8000)`** serves `/metrics` from a background thread.
- **`Counter`** for things that only add up, **`Gauge`** for values that move both ways.
- **We publish a time, not an age.** If the loop froze, a published age of "20 seconds" would stay at 20 forever and look healthy. With a time, `time() - timestamp` keeps growing.
- **Labels:** only `stream`, with two values. No user names.
- *Limit:* before the first successful round these gauges do not exist. An alert on "too old" would then stay silent, so M3 must also check for missing data.
