# M3 summary: transform, validation, quarantine, privacy

Date: 2026-12-21. All data is synthetic (simulator output).

## What was built and why
- **Transform** (`pipeline/transform.py`, pandas 3.1): user and admin events,
  which have different JSON shapes, become one flat table shape
  (`FACT_COLUMNS`). Two steps: lenient **staging** (a bad field becomes NA,
  never an exception) and **finalise** (category, username from the
  Keycloak user lookup, hashed IP, allow-listed details, UTC `event_date`).
- **Validation** (`pipeline/validate.py`): a table of 16 rules, each with an id,
  stream, description and a boolean-mask function. A row failing any rule is
  quarantined with every rule id it failed.
- **Quarantine** (`sql/002_quarantine.sql`, `pipeline/quarantine.py`): the event
  as received plus `rule_ids` (never empty, enforced by a CHECK); a rerun
  replaces the run's rows.
- **Privacy** (`pipeline/privacy.py`, ADR 0020): HMAC-SHA256 with `IP_HASH_KEY`
  for IPs (canonicalised first) and for typed usernames that matched no
  account; admin representations (names, emails) never copied; raw data kept
  30 days (deletion job in M5).
- **Run + CLI** (`run_transform.py`, `python -m pipeline transform --run-id`):
  reads only from raw, so any run still in raw can be replayed.
- **Docs**: ADR 0020 (privacy), ADR 0021 (rule set, realm check, unknown
  users), new `docs/DATA_QUALITY.md`, `DATA_MODEL.md` with the quarantine
  table and transform output, architecture code map, dated notes on ADRs
  0005, 0006 and 0019.

```mermaid
flowchart LR
    RAW[(raw_events)] --> RT[run_transform]
    RT --> ST[stage_events<br/>lenient]
    ST --> VA{16 rules}
    VA -->|fail| Q[(quarantine_events<br/>event + rule_ids)]
    VA -->|pass| FI[finalise<br/>HMAC IPs, username lookup,<br/>allow-listed details]
    FI --> OUT[clean rows → M4 load]
```

## Problems hit and decisions forced by real data
1. **Which fields are really required?** Instead of guessing, I measured null
   fields per event type on 1,482 landed events. Failed logins never have a
   session, `user_not_found` has no user, and a service-account login has no
   session. A naive "sessionId required" rule would have quarantined all 146
   failed logins, the events security cares most about.
2. **Realm check without permission.** The pipeline's account can't read the
   realm's own id (needs `view-realm`). Rather than widen its access, the rule
   checks that all events of a run carry the same realm id (strict majority),
   which is meaningful because the endpoint is realm-scoped (ADR 0021).
3. **"Unknown user" isn't an error.** ADR 0006 had listed it as a quarantine
   reason, but deleted users and service accounts produce real events. The
   first CLI run showed the pipeline's own service-account logins with no
   username: Keycloak leaves service accounts out of its user list. ADR 0021
   refines 0006; such rows get `username` = NULL.
4. **Typed usernames can be passwords.** People sometimes type their password
   into the username box; that text lands in `user_not_found` events. Only a
   keyed hash is kept, and only for unmatched attempts.
5. **mypy strict with pandas-stubs** rejected assigning plain lists to
   DataFrame columns; wrapping them in `pd.Series(..., index=..., dtype=object)`
   fixed it and also made index alignment explicit.

## Verified results (2026-12-21, 4 vCPU / 15 GiB, Docker 29.9.3, pandas 3.1.2)
| Check | Result |
|---|---|
| `ruff check`, `ruff format --check` | pass |
| `mypy` (strict) | no issues in 23 source files |
| `pytest` (unit) | 180 passed (88 new) |
| `pytest -m integration` | 24 passed (5 new) |
| GitHub Actions CI on `c44cced` | success (run 50755734156) |
| Mermaid diagrams in project docs | 14 of 14 render |
| CLI `migrate` | applied `002_quarantine.sql` |
| CLI extract + transform `m3-check-1` | 976 user + 8 admin events, 0 quarantined; rerun identical |
| CLI transform `m2-check-1` (replay from raw) | 1,396 + 86 events, 0 quarantined |

Saved in the project repo: `bench/results/2026-12-21-m3-transform-cli/`.
Functional checks only; no performance claims.

## Key decisions and trade-offs
| Decision | Why | Cost |
|---|---|---|
| HMAC, not plain SHA-256 | Small input space (IPv4) makes plain hashes reversible | Key must be protected; rotation breaks hash continuity |
| Hash only unmatched typed usernames | Keeps accidental passwords out; known users use id + lookup | Can't see *which* name was guessed, only repeats |
| Allow-list details | New Keycloak fields can't leak by default | Must add a key deliberately when a report needs it |
| Lenient staging, strict validation | One bad event never blocks a window | Two passes over the data |
| Rule table + meta-test + docs test | Rules, tests and docs can't drift apart | Small amount of extra test code |
| Realm consistency, not exact id | Least privilege | A run where *all* ids are wrong would pass |
| `as_of` = fetch time, not now | Replay gives the same verdict later | Needs `fetched_at` in raw (already there) |

## How to run it
```bash
set -a; . ./.env; set +a
export KEYCLOAK_URL=http://localhost:8080 WAREHOUSE_HOST=localhost WAREHOUSE_PORT=5433
python -m pipeline migrate
python -m pipeline extract --run-id try-1
python -m pipeline transform --run-id try-1 --sample 2
pytest                      # unit
pytest -m integration       # needs the stack
```

## 10 interview questions with model answers
1. **How do you validate data before loading?** A rule table in code: each
   rule returns a boolean mask of failing rows. A row failing any rule goes
   to a quarantine table with every failed rule id and the original JSON;
   passing rows continue. Validation is a filter, not just a report.
2. **Why quarantine instead of dropping or failing the run?** Dropping loses
   evidence; failing the run blocks every good event in the window. A
   quarantine keeps the bad rows with reasons, so they can be fixed and
   replayed from raw.
3. **How did you choose the rules?** I measured which fields are present per
   event type on real landed data, then required a field only where it is
   always present. Otherwise I'd have quarantined every failed login.
4. **How do you avoid false positives?** All 686 recorded real events run
   through the rules in a unit test and must pass; every bad-event test
   also checks that valid neighbours stay valid.
5. **How do you protect IP addresses?** HMAC-SHA256 with a secret key, after
   canonicalising the address. Plain hashing an IPv4 address is reversible by
   brute force. The keyed hash still supports counting failures per IP.
6. **What about usernames?** For known users I store the user id and look the
   username up from Keycloak. For attempts that matched no account I store
   only a keyed hash, because people sometimes type their password there.
7. **How do you handle different schemas in one table?** Both streams are
   staged into the same columns: admin events map the actor into `user_id`,
   the operation into `event_type` (`ADMIN_UPDATE_USER`), and the specifics
   into an allow-listed `details` JSON with a derived `action`.
8. **How do you keep docs and code in sync?** The rule table in
   `DATA_QUALITY.md` is parsed by a unit test and must equal the rules in
   code; another test fails if a rule has no broken-event test.
9. **Why keep `as_of` instead of using the current time for the future-time
   rule?** So a replay of old raw data gives the same verdict as the original
   run: validation depends only on stored data.
10. **How would you replay quarantined events after fixing a rule?** Rerun the
    transform for the affected run ids while their raw pages are kept (30
    days). The run's quarantine rows are replaced, and from M4 the load is
    idempotent, so the fixed rows load once.

## 5 teach-back questions for you (answer in chat)
1. Why is `HMAC(key, ip)` safe to store when `SHA256(ip)` is not? What would an
   attacker need to reverse each?
2. A `LOGIN_ERROR` event has no `sessionId`. Why isn't it quarantined, and how
   did we know that rule was safe?
3. Walk through what happens to an event whose `time` is the string
   `"10:30"`: in staging, in validation, and in the database.
4. The same transform is run twice for one run id. Which line makes sure the
   quarantine table doesn't hold two copies, and why is it inside a
   transaction?
5. Why is "user id not found in the user lookup" not a validation failure?
   Give two real cases.
