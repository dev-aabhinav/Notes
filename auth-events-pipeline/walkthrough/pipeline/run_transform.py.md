# `pipeline/run_transform.py`, `pipeline/quarantine.py`, `sql/002_quarantine.sql`, and the `transform` CLI

## `sql/002_quarantine.sql`
The "check later" tray as a table:
- `rule_ids text[]` with `CHECK (cardinality(rule_ids) > 0)`: a PostgreSQL
  **array** column; the CHECK makes a reasonless quarantine row impossible.
- `event jsonb`: the event exactly as received (raw IP included, so the
  table follows the raw 30-day retention, ADR 0020).
- `event_time` nullable: NULL when the time itself was the problem.
- `UNIQUE (run_id, stream, event_key)`: one copy per run and event.
- Indexes: `(quarantined_at)` for "what failed today" and retention deletes;
  a **GIN index** on `rule_ids`. GIN ("generalized inverted index") indexes
  each element of an array, so `WHERE rule_ids @> ARRAY['invalid_ip']`
  ("contains") doesn't scan the table.

## `pipeline/quarantine.py`: `replace_quarantine(conn, run_id, stream, frame)`
Same idempotency pattern as raw landing: `DELETE` the run's rows for that
stream, then `executemany` INSERT. Doesn't commit; the caller's transaction
makes delete + insert atomic. `pd.isna(event_time)` → NULL; otherwise
`.to_pydatetime()` because psycopg needs a Python `datetime`, not a pandas
`Timestamp`. Note it deletes even when the new frame is empty: a rerun after
a rule fix clears the old quarantine rows of that run.

## `pipeline/run_transform.py`
```mermaid
flowchart LR
    W[read_window] -->|none landed| SKIP[skip stream]
    W --> P[read_pages] --> E[events_from_pages] --> S[stage_events]
    S --> V["validate<br/>(window, as_of = latest fetched_at)"]
    V --> Q["replace_quarantine<br/>(own transaction, committed)"]
    V --> F[finalise] --> R[TransformResult.rows]
```
- **Reads only `raw_events`**, never Keycloak: replayable for any run still
  in raw. (The CLI run replayed the M2 run `m2-check-1` this way: 1,482 events,
  0 quarantined.)
- `user_lookup(users)`: Keycloak's user list → `{id: username}`, skipping
  malformed entries. The CLI fetches it once per run with
  `KeycloakClient.list_users()`; tests pass a dict directly.
- `StreamTransform`: per-stream counts (events, valid, quarantined, rule
  counts, seconds), the future run metrics of M4.
- `TransformResult.rows`: clean rows of both streams (`pd.concat`), or an empty
  frame with `FACT_COLUMNS` when nothing was landed. M4 will load these in the
  same transaction that advances the watermark.

## `python -m pipeline transform --run-id ID [--sample N]`
Prints one JSON line per stream and N sample clean rows. Printing a sample:
`astype(object)` + `where(notna, None)` turns pandas NA/NaT into JSON `null`.
`_client(settings)` was extracted so `extract` and `transform` build the
Keycloak client the same way.

## Real run (2026-12-21, project repo `bench/results/2026-12-21-m3-transform-cli/`)
| Command | Result |
|---|---|
| `migrate` | applied `002_quarantine.sql` |
| `extract --run-id m3-check-1` | 976 user, 8 admin events |
| `transform --run-id m3-check-1` (twice) | 976 + 8 valid, 0 quarantined, same both times |
| `transform --run-id m2-check-1` (replay) | 1,396 + 86 valid, 0 quarantined |

Functional check only; no timing claims.

## Integration tests (`tests/integration/test_transform_pipeline.py`)
| Test | Proves |
|---|---|
| `test_migration_002_creates_quarantine_table` | Table exists; empty `rule_ids` rejected by the CHECK |
| `test_real_keycloak_events_transform_without_quarantine` | Last 2 h of real events: 0 quarantined, unique keys, every IP hashed, known users get usernames, no documentation-range IP in the output |
| `test_injected_bad_events_go_to_quarantine_with_reasons` | Late, bad-IP and unknown-type events injected into raw → exactly those 3 quarantined with the right `rule_ids`, original JSON stored |
| `test_rerunning_a_transform_replaces_its_quarantine` | Rerun → same 3 rows, not 6 |
| `test_a_run_that_landed_nothing_transforms_to_nothing` | Unknown run id → empty result |

*Why inject at raw?* Keycloak stamps every event itself, so you can't make it
emit a broken or late event through its API. Raw landing is exactly where a
corrupted response would sit, so injecting there tests the real path.
