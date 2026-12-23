# `pipeline/__main__.py`

## What this file is for
The command line: `python -m pipeline <command>`. Running a package with
`-m` executes its `__main__.py`. Every step of the pipeline can be run by
hand, without Airflow, which is how M2–M4 were built and how a repair or a
BigQuery re-copy is done (RUNBOOK).

**Analogy.** The clerk's desk, where the warden can say "copy just this
hour", "rewrite that page" or "photocopy these days again" without waiting
for the alarm clock.

## Concepts
- **`argparse` subcommands.** `add_subparsers(dest="command", required=True)`
  gives `migrate`, `run`, `bigquery-sync` and so on, each with its own flags
  and `--help`.
- **`type=` converters.**
  - `_utc` turns `2026-12-20T10:30:00Z` into an aware UTC datetime and
    refuses a time without a zone.
  - `date.fromisoformat` parses `YYYY-MM-DD`.
  - Bad input becomes a clean argparse error, not a stack trace.
- **Exit code.** `main()` returns an int; `raise SystemExit(main())` makes
  it the process's exit status. 0 means OK. `bigquery-check` returns 1 when
  counts differ, so scripts and CI can act on it.

## Block by block
- **The docstring** is the `--help` text (`description=__doc__`), so the
  usage is written once.
- **`_days(start, end)`** (M6).
  - Both dates or neither: neither returns `None` ("let the sync decide").
  - Only one date, or an end before the start, exits with a clear message.
  - Otherwise it returns every day in between, both ends included.
- **`bigquery-sync` / `bigquery-check`** (M6).
  - Refused up front if `settings.bigquery_enabled` is false, with a message
    pointing to the RUNBOOK. Exit status 1, nothing touched.
  - The BigQuery module is imported only inside these branches, so the other
    commands never load the Google libraries.
  - `bigquery-sync` uses today's UTC date for the lookback.
- **`migrate`, `transform`, `load`, `run`, `extract`** (M2–M4).
  - Without `--start/--end`, `extract` and `run` use `last_full_interval(now)`
    (shared with Airflow's manual runs since M5).
  - The run id defaults to `manual__<UTC time>`.
- **Variable names.** Each branch uses its own variable (`synced`, `counts`,
  `result`, ...). mypy caught one shared name being given two different types
  in M6.

## Edge cases and tests
| Case | Test |
|---|---|
| Default interval (last full 15 minutes) | `tests/unit/test_pipeline_cli.py::test_last_full_interval` |
| A time without a zone | Refused by `_utc` (argparse error); no automated test yet |
| BigQuery commands without configuration | Run by hand in M6 (`bench/results/2026-12-23-m6-bigquery/output.txt`: message, exit 1) |
| `_days` | Exercised through the sync's `days=` path in `tests/integration/test_bigquery_sync.py` |

## What would break if removed
Airflow would still run, but there would be no way to repair a gap (the
M5 repair used `run --backfill`), to re-copy BigQuery days, or to run
anything without a scheduler.

## M7: `summaries`, and `migrate` sets the dashboard password (added 2026-12-23)
- **`migrate`** now also calls `set_dashboard_password` when
  `DASHBOARD_DB_PASSWORD` is set, and prints
  `{"applied": [...], "dashboard_password_set": true}`.
  - The live run applied `005_summaries.sql`. A re-run prints
    `"applied": []`: migrations are idempotent and the password is just set
    again.
- **`summaries [--day D] [--days N]`** rebuilds N days (default 3) ending
  with D (default today, UTC) and prints the `RebuildResult` as JSON:

  ```bash
  docker compose run --rm pipeline summaries --day 2026-12-23 --days 5
  {"first_day": "2026-12-19", "last_day": "2026-12-23", "rows": {...}, "seconds": 0.043}
  ```

  - `type=date.fromisoformat` makes argparse reject a malformed date with a
    usage error.
  - The import of `pipeline.summaries` is inside the branch, like the
    BigQuery commands: commands you don't run don't load their modules.
- **Where to run it.** The Airflow containers hold the settings as
  Connections, not plain environment variables. So
  `docker compose exec airflow-scheduler python -m pipeline ...` fails with
  `missing required settings`.
  - This was found in M7; the M6 RUNBOOK had that mistake for
    `bigquery-sync`.
  - The fix is the one-shot Compose service `pipeline` (profile `cli`):
    `docker compose run --rm pipeline <command>`. See `docker-compose.yml.md`.
