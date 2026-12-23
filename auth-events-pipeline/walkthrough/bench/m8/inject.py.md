# `bench/m8/inject.py`

## What this file is for
It writes synthetic events **straight into Keycloak's event tables**, then
checks what the pipeline did with each one. Two kinds:
1. **Known-bad events** (`bad`): one broken thing per case, 5 events per case,
   to prove each validation rule catches what it should, end to end through
   the real API, extract, transform and load.
2. **Late events** (`late`): valid logins with an **old** `event_time`,
   written after the watermark has passed that time.

**Plain English.**
- Bad events: the inspector slips deliberately wrong lines into the guard's
  logbook (a room number that isn't a room number, a missing name) and checks
  that every one ends up in the "check later" tray, not in the register.
- Late events: lines written into the logbook with an earlier time, after
  the clerk has already copied past that point. Did re-reading the last lines
  catch them? If not, does a backfill?

## Concepts (first time they appear)
- **Why the database and not the API.** Keycloak sets `event_time` itself
  when it records an event, and validates what it stores. You can't ask it to
  record an event "from yesterday" or one without a client. A row committed
  into `event_entity` now with an older time is exactly what a late commit
  looks like to the events API, which is what the overlap window exists for.
- **Copy a real event, change one thing.** The script copies the newest real
  LOGIN (and the newest admin event with an actor) and changes one field per
  case. Everything else is realistic, so exactly one rule (or exactly two, for
  `two_problems`) should fire, and the check compares the rule set exactly.
- **Not injectable.** Some rules can't be reached through Keycloak at all,
  and the file lists why (`NOT_INJECTABLE`):
  - the realm filter;
  - Keycloak's primary key;
  - Keycloak always setting a time and a type;
  - the API's time window.
  Those rules are covered by the unit tests of `pipeline/validate.py`.
- **Safe values.** Inventing a new *enum* value (a made-up `type`) could make
  Keycloak's API fail to read its own table. So `unknown_event_type` uses
  `UPDATE_PASSWORD`, a real Keycloak type that this realm doesn't emit, and
  `unknown_admin_operation` uses `resource_type = 'user'`, a plain string
  column, lower case.

## Block by block
- `BAD_CASES`: case → (stream, expected rule ids, changed fields). For
  `error_without_code`, the type becomes `LOGIN_ERROR`, the error is
  removed, and the session is removed too (failed logins have none), so only
  that one rule fires.
- `_literal`: SQL literal quoting (`'` doubled, `None` → `NULL`). The values
  come from Keycloak's own rows and this file, not from users.
- `_latest(...)`: the newest matching row as a dict; empty strings from
  `psql -A` become `None`.
- `insert_user` / `insert_admin`: one `INSERT` each, with the realm id and
  the time in epoch milliseconds.
- `inject_bad(per_case)`: event times 20 s before now, 10 ms apart, so all
  of them fall inside the next run's window.
- `inject_late(at, count, label)`: valid LOGINs at `at`, `at + 1 s`, and so
  on, each with a new session id.
- `check(files)`:
  - for each case: injected, loaded, quarantined with exactly the expected
    rules, quarantine rows (one per run that read the event), and neither;
  - for each loaded late event: when it was loaded, by which run, and how
    many minutes after its event time;
  - `RESULT: OK` only if every bad event was quarantined as expected and
    none was loaded.
  - A first version crashed on the late cases (`[] and ...` returns `[]`,
    which `sum` can't add). `bool(...)` fixed it, and the saved output is
    from the fixed version.
- `main`: writes a JSON file per injection with `inserted_at`, the command,
  every event and the non-injectable list, so the check can be rerun later.

## Results (2026-12-23)
- Bad events (injected 13:02:07 UTC; the 13:15 run read them): all 50 were
  quarantined with exactly the expected rule ids, 0 were loaded, and that
  run's `rows_quarantined` was 50.
- Late events (inserted 13:02:35–13:02:42, watermark at 13:00):

  | Case | event_time | Incremental run | After repair |
  |---|---|---|---|
  | a | 12:58 | loaded by the 13:15 run (overlap starts 12:50) | – |
  | b | 12:37 | missed (outside the overlap) | loaded by a backfill |
  | c | Dec 21 09:20 | missed | loaded by a backfill |
  | d | Dec 19 22:20 | missed | loaded by a backfill |

  The reconcile showed 20 missing before and 0 after.

## Cleanup
- The injected bad events stay in Keycloak's tables until someone removes
  them (or Keycloak expires them after 7 days).
- An M1 test checks that Keycloak's admin events always name an actor, so
  after the measurements the 50 bad events were deleted by id
  (`cleanup_injected_bad.txt` in the results folder).
- The valid late events stay.

## What would break if removed
"The checks work" would rest only on unit tests with hand-made rows. This
file proves it on events that travel through the real Keycloak API. It also
shows the limit of the overlap window honestly: events later than 10 minutes
are missed until a backfill.
