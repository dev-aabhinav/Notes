# `pipeline/validate.py`

## What this file is for
Splits staged events into **valid** rows (continue to the fact table) and
**quarantined** rows (kept aside with every reason they failed). ADRs 0006 and
0021; the rule list is mirrored in the project's `docs/DATA_QUALITY.md`.

**Analogy.** The supervisor checks each rough-copy line before it goes into
the register. Doubtful lines go into the "check later" tray with a note:
"no time written", "gate number doesn't exist". Nothing is thrown away;
nothing doubtful gets into the register.

## Concepts
- **Boolean mask**: a Series of True/False, one per row. `df[mask]` keeps rows
  where it's True; `~mask` flips it. Every rule returns a mask that is True
  for **failing** rows.
- **Data-driven design (rule table)**: rules are data (`RULES` tuple), and the
  engine is a short loop. Adding a rule = one entry + one test; the engine
  doesn't change.
- **`isin`, `str.fullmatch`, `duplicated(keep="first")`, `value_counts()`**:
  pandas column operations used by the rules.
- **NA in boolean logic**: comparisons with NA give NA, not False. `_isin` and
  the `.fillna(False)` calls make sure a missing value never accidentally
  passes or crashes a rule.

## Block by block
- **Constants**:
  - `KNOWN_USER_EVENT_TYPES`: the realm's 10 enabled types. An unknown type
    means the realm config and the pipeline disagree: stop and decide.
  - `KNOWN_ADMIN_OPERATIONS`: Keycloak's fixed 4 operations.
  - `_RESOURCE_TYPE`: only the shape is checked (UPPER_SNAKE), because
    Keycloak adds resource types between versions; a membership list would
    quarantine events after every upgrade.
  - `_UUID`: Keycloak's default user-id shape.
  - `TYPES_REQUIRING_USER` / `TYPES_REQUIRING_SESSION`: from **measurement**,
    not guessing. On 1,482 landed events, successful events always had both,
    `CLIENT_LOGIN` had a user but no session, errors never had a session, and
    only `user_not_found` lacked a user.
  - `DEFAULT_FUTURE_SKEW = 5 min`: tolerance for clock differences.
- **`ValidationContext`**: what rules need besides rows: the extract window
  and `as_of` (latest page `fetched_at`). Using fetch time instead of "now"
  makes replay give the same verdict next month as today: deterministic.
- **`Rule`** dataclass: `rule_id`, `streams`, `description`, `failing`.
- **`_realm_id_inconsistent`**: the pipeline can't read the realm's id (needs
  `view-realm`, rejected for least privilege). The endpoint is realm-scoped,
  so all events of a run must share one id. Expected = the id held by a
  **strict majority**; others are flagged. Without a majority, nothing is
  trustworthy, so every row with an id is flagged.
- **`RULES`**: the 16 rules (see the table in `DATA_QUALITY.md`). Kept as
  compact lambdas with `# fmt: skip` so the whole table reads like a
  spec on one screen.
- **`ValidationResult.rule_counts()`**: per-rule counts for run metrics (a row
  counts once for each rule it failed).
- **`validate(staged, ctx)`**:
  1. Refuse mixed streams (rules differ per stream).
  2. One boolean column per applicable rule in `failures`.
  3. `bad = failures.any(axis=1)`: failed at least one rule.
  4. Quarantined rows get `rule_ids` = every rule they failed (so one look
     tells you everything wrong with a row).

## Edge cases and tests (`tests/unit/test_validate.py`)
| Case | Test |
|---|---|
| 28 deliberately broken events, one per case, next to valid neighbours that must stay valid | `test_each_bad_event_is_quarantined_with_the_right_reason` |
| Every rule has a broken-event case (meta-test) | `test_every_rule_has_at_least_one_bad_event_case` |
| All 686 recorded real events pass (no false alarms) | `test_real_recorded_events_all_pass` |
| Errors without session, user_not_found without user, CLIENT_LOGIN without session pass | `test_legitimate_events_without_user_or_session_pass` |
| A row lists all its failures | `test_a_row_lists_every_rule_it_fails` |
| Exactly at the 5-min skew is not future | `test_time_up_to_the_allowed_skew_is_not_future` |
| Minority realm id / no majority | two realm tests |
| Duplicates keep the first | `test_duplicate_event_keys_keep_the_first_and_quarantine_the_rest` |
| Empty input, rule counts, mixed streams rejected | three tests |

And `tests/unit/test_data_quality_doc.py` fails if the rule table in
`docs/DATA_QUALITY.md` and `RULES` disagree (docs can't drift from code).

## What would break if we removed...
- **The measurement-based required-field lists** (e.g. requiring `sessionId`
  on every event): all 146 failed logins in the first data set would be
  quarantined, which is exactly the events security cares most about.
- **`fillna(False)` / `_isin`**: an NA event type could make a mask NA, and
  boolean indexing with NA raises.
- **Using "now" instead of `as_of`**: replaying old raw data could flag events
  differently from the original run.
- **Listing all failed rules** (stopping at the first): triage would need
  several fix-and-replay rounds to discover each problem.
