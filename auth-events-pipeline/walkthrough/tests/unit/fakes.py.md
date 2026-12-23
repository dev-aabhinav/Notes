# `tests/unit/fakes.py`, the M2 unit tests, and `scripts/record_keycloak_fixtures.py`

## Recorded fixtures (`scripts/record_keycloak_fixtures.py`)
Logs in as `pipeline-extractor`, downloads the first 600 user events, all admin
events and all users from the running Keycloak, and writes them to
`tests/fixtures/keycloak/*.json` (sorted keys, indented, so git diffs are
readable). The recorded set contains 3 milliseconds with ties. All of it is
simulator data: fake names, `.example` emails, documentation IPs. Re-record
after a Keycloak upgrade and re-run the tests.

**Why recorded data instead of hand-written JSON?** A hand-written fake
response reflects what I *think* Keycloak returns. A recording is what it *does*
return: real field names, nulls, nested `details`, admin `representation`
strings.

## `FakeKeycloak`
Implements `get_admin(resource, params)` with Keycloak 26.8's rules (ADR 0015):
inclusive `dateFrom`/`dateTo`, sort by time only (descending unless
`direction=asc`), `first`/`max`, `max=-1` for "no limit". It records every
request so tests can assert the exact sequence.

The key trick, **`shuffle_ties=True`**: shuffle the selected rows, then sort
by time with Python's **stable** sort. Equal times keep their shuffled order, so
each request returns same-millisecond events in a new random order: exactly the
undefined behaviour of the real database, made reproducible by a seed.

## `ScriptedSession` (in `test_keycloak_client.py`)
A fake `requests.Session` whose `request()` returns (or raises) a scripted list
of outcomes in order, e.g. `token(), FakeResponse(503), FakeResponse(200, [...])`.
Each test reads like a story of what the network did.

## Techniques worth naming in an interview
- **Proving the bug before the fix**: `test_naive_offset_paging_loses_events_when_ties_reorder`
  runs the naive offset approach and asserts it **fails** for at least one of 10
  seeds, while time-based paging succeeds for all 10. The test documents *why*
  the design exists.
- **Property-style checks**: "every event exactly once, no duplicates" for page
  sizes 1 to 1000 and tie storms bigger than a page.
- **Injected clock/sleep/rng**: token expiry and backoff are tested exactly
  without waiting.
- **Contract tests for bad responses**: four malformed responses must each stop
  the extract with a clear `ExtractError`.

## Tests and counts (M2)
Unit: 92 total (`test_extract.py`, `test_keycloak_client.py`, `test_window.py`,
`test_keys.py`, `test_pipeline_cli.py` added). Integration: 19 total (8 new in
`test_extract_pipeline.py`). All passed on 2026-12-20.

## M6: `FakeBigQuery`, `FakeLoadJob`, `FakeQueryJob` (added 2026-12-23)
An in-memory stand-in for `google.cloud.bigquery.Client`, implementing only
the four methods `BigQueryLike` declares.

- **`load_table_from_file`.**
  - It really parses the NDJSON bytes it receives, so tests see exactly what
    BigQuery would.
  - It stores the rows under the destination (`table$YYYYMMDD`), *replacing*
    what was there, which is the WRITE_TRUNCATE behaviour that matters.
  - It returns a job with `job_id` and `output_rows`.
- **Failure knobs.**
  - `fail_days = {"20261222"}`: that day's job raises from `.result()`, the
    way a real failed job does.
  - `wrong_count = True`: the job reports one row fewer than sent.
- **`on_load` hook.** Called before the job "runs". The lock test uses it to
  look at `pg_locks` from another connection at exactly that moment.
- **`query`.** Records the SQL and job config, and returns `query_rows`.
- **Where its honesty ends.** It doesn't check the disposition or the
  schema. The unit tests check those on the real config objects
  (`to_api_repr()`), and the WRITE_APPEND mutation was caught there, not
  here.
- **Also used by** `bench/results/2026-12-23-m6-bigquery/fake_sync.py`, the
  functional run over the live warehouse.
