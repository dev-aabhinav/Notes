# `tests/integration/test_keycloak_events_api.py` and `conftest.py`

## What these files are for
Executable evidence for ADR 0015: each behaviour the extractor relies on
(time filter, bounds, ordering, paging, IDs, admin representation, permissions)
is asserted against the **real running Keycloak**. When Keycloak is upgraded,
re-running these tests tells you whether the extractor's assumptions still hold.

**Analogy.** Before designing the clerk's copying routine, the warden tests the
guard: "if I ask for lines from 10:00 to 10:15, is the 10:15 line included? Are
lines numbered? If I ask for the next page, do I ever see a line twice?"

## Concepts
- **Integration test**: tests several real components together (here: our
  HTTP calls + Keycloak + its database). Slower, needs Docker; marked
  `pytestmark = pytest.mark.integration`, so the default `pytest` run skips
  them and `pytest -m integration` runs them.
- **Fixture scopes**: `scope="session"` / `"module"` create the object once and
  share it across tests (one token, one download of all events), instead of once
  per test.
- **`pytest.skip(...)`** inside a fixture: if the precondition isn't met (no
  secret, not enough events yet), tests are reported as *skipped*, not failed,
  with the reason.
- **`conftest.py`**: pytest loads it automatically; fixtures defined there are
  available to every test in the folder. Ours reads `.env` (minimal parser) so
  you don't have to export variables, and switches the URL to
  `http://localhost:8080` because the tests run on the host, not in Compose.

## The tests
| Test | Proves |
|---|---|
| `test_service_account_can_read_events_and_users` | The least-privilege client (with `kc-admin-api` scope) can read the three resources it needs |
| `test_default_page_is_100_newest_first` | Without parameters: 100 rows, descending time. A forgotten `max` would silently cap every extract at 100 |
| `test_direction_asc_sorts_oldest_first` (user, admin) | `direction=asc` works on both endpoints |
| `test_epoch_millis_filter_is_inclusive_on_both_ends` (user, admin) | `dateFrom=dateTo=t` returns the event at `t`; `t+1` and `t-1` exclude it. So the extractor must send `dateTo = end - 1` for a half-open window |
| `test_date_string_means_the_whole_utc_day` | `yyyy-MM-dd` = the UTC day, same result as millisecond bounds |
| `test_malformed_date_is_rejected` | 400 with a message, not a silent ignore |
| `test_every_event_has_a_unique_id_that_is_stable` | IDs exist, are unique, and a closed past window returns the same IDs twice |
| `test_first_and_max_page_through_a_closed_window` | Offset paging covers a past window **except possibly events that share a millisecond**: the test allows misses only among tied events. This is the exact risk that makes us page by time |
| `test_admin_events_carry_representation_without_passwords` | CREATE events have representation; no `credentials` leak into admin events; every admin event has an actor |

## Results
11 passed on 2026-12-19, saved in the project repo at
`bench/results/2026-12-19-m1-keycloak-api-survey/integration-tests.txt`.

## Why "half-open" windows matter
A window `[10:00, 10:15)` includes 10:00:00.000 and excludes 10:15:00.000; the
next window `[10:15, 10:30)` starts exactly there. Every millisecond belongs to
exactly one window: no gaps, no double-counting. Because Keycloak's `dateTo` is
**inclusive**, sending `dateTo=10:15:00.000` would put an event at exactly that
millisecond into *both* windows. Harmless thanks to dedupe by event key, but
sloppy. Sending `end - 1` keeps windows exact.
