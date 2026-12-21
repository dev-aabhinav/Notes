# `pipeline/transform.py`

## What this file is for
Turns raw Keycloak events (nested JSON, two different shapes) into one flat,
typed table, in two steps with validation in between.

**Analogy.** The clerk rewrites each photocopied line into the master
register's neat columns: time, who, what kind of visit, which gate, result.
First a rough copy where anything unreadable is left blank (staging); the
supervisor checks it (validation); then the fair copy where addresses become
codes and margin scribbles are left out (finalise).

```mermaid
flowchart LR
    R["raw events<br/>(user or admin JSON)"] --> S["stage_events<br/>lenient: bad → NA"]
    S --> V{validate.py}
    V -->|valid| F["finalise<br/>category · username lookup ·<br/>ip_hash · attempt hash · details"]
    V -->|failed| Q[(quarantine)]
    F --> O["FACT_COLUMNS rows"]
```

## Pandas concepts (first time they appear)
- **DataFrame**: a table in memory; **Series**: one column. Operations on a
  whole column at once ("vectorised") replace Python loops.
- **dtype**: a column's type. We set them explicitly instead of letting pandas
  guess:
  - `"string"`: nullable text, missing = `pd.NA`. (Without it, missing text
    can show up as `None`, `NaN` or `"nan"`, which is a classic source of bugs.)
  - `"Int64"` (capital I): nullable integer. A plain int column with one
    missing value silently becomes float, and epoch milliseconds (13 digits)
    then risk losing precision.
  - `datetime64[..., UTC]`: time-zone-aware timestamps.
- **`pd.NA` / `NaT`**: "missing" for nullable types / for datetimes.
- **`pd.to_datetime(ms, unit="ms", utc=True)`**: epoch ms → UTC timestamps;
  NA → NaT.
- **`.map(dict_or_function)`**: transform each value. With a dict, a key that
  isn't found gives NA, which is exactly what the user lookup needs.
- **`.where(condition)`**: keep values where the condition holds, NA elsewhere.
- **`.dt.date`**: the calendar date of each timestamp.
- **Index alignment**: assigning a Series to a column matches rows by index
  label, not position. That's why finalise builds `out` with
  `index=valid.index` and wraps lists in `pd.Series(..., index=valid.index)`.

## Block by block
- **Module docstring**: the two steps, and why staging must never raise: a
  broken event has to reach validation so it is quarantined *with a reason*
  instead of crashing the run and blocking every good event in the window.
- **`STAGED_TEXT_COLUMNS` / `STAGED_COLUMNS` / `FACT_COLUMNS`**: fixed column
  lists. Even an empty input produces a frame with all columns, so later code
  (and M4's load) can rely on the shape.
- **`KEPT_USER_DETAILS`**: an **allow-list** (keep only the named keys), not a
  deny-list. If Keycloak adds a new detail field tomorrow, it is dropped by
  default instead of leaking into the warehouse. Token ids are deliberately
  excluded: they are security-sensitive and useless for reporting.
- **`_text`, `_time_ms`, `_mapping`**: lenient converters. `_time_ms` excludes
  `bool` because in Python `True` is an `int` (`isinstance(True, int)` is True).
- **`_stage_user`**: picks fields from the top level and `details`.
- **`_stage_admin`**: admin events are shaped differently: *who* is in
  `authDetails` (actor user id, IP, internal client id), *what* in
  `operationType`/`resourceType`/`resourcePath`/`representation`. The event
  type becomes `ADMIN_<op>_<resource>` so both streams share one `event_type`
  column.
- **`stage_events(stream, events)`**: builds one dict per event (plus the
  `event_key` and the untouched `raw` event for quarantine), then sets dtypes
  and converts time. *Why build rows in Python instead of `pd.json_normalize`?*
  The two streams nest different fields and each field needs its own lenient
  conversion; ADR 0005 got a dated note about this.
- **`category(event_type)`**: `ADMIN_*` → admin_action, `*_ERROR` → failure,
  LOGIN/CLIENT_LOGIN → success, REFRESH_TOKEN/CODE_TO_TOKEN → token, LOGOUT →
  logout, anything else → other.
- **`admin_details(row)`**: the minimised facts about an admin change: the
  target user id parsed from `resourcePath` (`users/<id>...`), the derived
  `action`, `enabled` if the request set it, role names for role mappings.
  Names and emails in the representation are never copied. Subtle rule:
  `enable_user` only when the request changed nothing but `enabled`; a full
  profile update that includes `enabled: true` is `update_user`, because the
  event doesn't tell us the previous state.
- **`finalise(valid, realm, users, ip_hash_key, run_id)`**: builds the
  final columns:
  - `event_date` = UTC day of `event_time` (the partition key in M4);
  - `username` = lookup by `user_id`. A missing key gives NA, which is fine
    for deleted users and for service accounts (Keycloak hides them from the
    user list, as the first CLI run showed);
  - `username_attempt_hash` only where `user_id` is NA (the `.where`);
  - `ip_hash` via `privacy.hash_ip`;
  - `details` allow-listed (user) or `admin_details` (admin).

## Edge cases and tests (`tests/unit/test_transform.py`)
| Case | Test |
|---|---|
| Fixed columns and dtypes | `test_staging_has_fixed_columns_and_types` |
| Broken fields (text time, int type, non-dict details) → NA, no exception, raw kept | `test_staging_never_raises_on_broken_fields` |
| Empty input → empty frames with all columns | `test_empty_input_gives_empty_frames_with_all_columns` |
| Admin actor/IP from authDetails | `test_admin_fields_come_from_auth_details` |
| One login → exact fact row | `test_login_becomes_one_fact_row` |
| 23:59:59.999 UTC stays on that UTC date | `test_event_date_is_the_utc_day` |
| No raw IP, typed username or token id anywhere in the output | `test_no_raw_ip_or_typed_username_or_token_id_reaches_the_output` |
| Allow-listed details | `test_details_keep_only_the_allow_listed_keys` |
| Attempt hash only for unmatched users | `test_unknown_usernames_are_hashed_only_when_keycloak_found_no_user` |
| User missing from lookup kept, no username | `test_a_user_missing_from_the_lookup_gets_no_username_but_is_kept` |
| Categories (9 cases) | `test_category` |
| disable / enable / profile / roles / create / bad JSON / other resource | 6 admin tests |
| 686 recorded events: unique keys, all IPs hashed, expected categories and actions | `test_recorded_events_transform_with_expected_categories_and_actions` |

## What would break if we removed...
- **Lenient staging** (raising on bad fields): one corrupt event fails the whole
  run, and the good events of that window wait until someone fixes it.
- **Explicit dtypes**: NA handling would vary with the data (e.g. a column with
  only missing values comes out as floats), and M4's load would see different
  types from run to run.
- **The allow-list**: token ids and future detail fields leak into the
  warehouse.
- **`.where(user_id.isna())`**: we'd store hashes of every typed username for
  known users too: more pseudonymous personal data, and no new information.
