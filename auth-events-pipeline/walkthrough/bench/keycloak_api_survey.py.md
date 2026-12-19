# `bench/keycloak_api_survey.py`

## What this file is for
A read-only script that downloads all current events and admin events and
prints a JSON summary: totals, counts by type/error and by admin operation,
how many milliseconds hold more than one event, and how many events lack an
`id`, `userId` or `sessionId`. Its output is saved under `bench/results/` with
the date, command, traffic description and machine specs, because the honesty
rule says every number in the docs must come from a saved run.

## Block by block
- **`load_env()`**: same minimal `.env` reader idea as the integration
  `conftest.py`; real environment variables win (`{**file, **os.environ}`).
- **Token**: client-credentials grant as `pipeline-extractor`, the same
  least-privilege identity the pipeline will use.
- **`fetch(resource)`**: `max=-1&direction=asc` returns everything in time order.
  Fine for a survey of a few thousand events; the extractor will **not** do this
  (it pages by time, ADR 0015).
- **`per_ms = Counter(e["time"] ...)`**: counts events per millisecond; any count
  > 1 is a **tie**, the case that breaks offset paging.
- The `missing userId` / `missing sessionId` counts feed the validation design in
  M3: `user_not_found` errors have no userId, and error events have no session.

## The M1 result (2026-12-19)
897 user events and 82 admin events after a few minutes of traffic; 3
milliseconds held 2 events each; 0 events without `id`; 0 duplicate IDs;
2 events without `userId` (both `user_not_found`); 114 without `sessionId` (all
error events and client logins). Full output:
`bench/results/2026-12-19-m1-keycloak-api-survey/survey.json`.
This is a description of the data, not a performance measurement.
