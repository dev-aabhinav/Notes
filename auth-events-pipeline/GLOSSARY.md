# Glossary: auth-events-pipeline

Each entry: the hostel-register analogy first, then the technical meaning.
"(Mx)" = the milestone where the code using it is built.

**The running analogy.** A hostel gate register. Keycloak is the security guard
writing every entry, failed entry and pass renewal in a logbook. The warden's
clerk collects new pages every 15 minutes (extract), keeps a bookmark (watermark),
re-reads the last few lines (overlap), rewrites them neatly (transform), puts bad
pages in a "check later" tray (quarantine), copies them into the master register
without ever duplicating an entry (idempotent load), one book per day
(partitions), and the warden writes a daily report (summary).

## Identity and events
- **Identity server / IdP (Keycloak)**: the guard. Software that logs users in
  and issues tokens, and records what happened.
- **Realm**: one hostel. An isolated set of users, clients and settings in
  Keycloak. We use one, `demo`.
- **Client**: an application that users log in to (a door of the hostel).
- **User event**: a logbook line about a person: `LOGIN`, `LOGIN_ERROR`,
  `REFRESH_TOKEN`, `LOGOUT`.
- **Admin event**: a logbook line about a change to the rules or the residents
  list: create/update/delete a user, role changes. "With representation" means
  the JSON of the changed object is attached.
- **Admin REST API**: the window where the clerk asks the guard for pages. HTTP
  endpoints like `/admin/realms/{realm}/events`.
- **Access token / client credentials grant**: the clerk's temporary visitor
  pass. The service-account client sends its ID and secret, gets a short-lived
  token, and sends it as `Authorization: Bearer <token>` (M2).
- **Service account / least privilege**: give the clerk a key that opens only
  the logbook cabinet, not the warden's office. Roles `view-events`, `view-users`.

## Extraction
- **Incremental extract**: copy only new pages, not the whole logbook every time.
- **Watermark**: the clerk's bookmark, "copied up to 10:45". Stored in
  `pipeline_state` (M2).
- **Overlap window**: re-reading the last 10 minutes before the bookmark in case
  the guard wrote a line late (M2).
- **Late-arriving event**: a line written in the logbook with an earlier time
  than lines already copied.
- **Pagination (`first`/`max`)**: the guard hands over 100 lines at a time;
  `first` is where to start, `max` how many (verified in M1).
- **Raw landing**: photocopy the pages exactly as received before rewriting
  anything, so you can redo the rewrite later (replay) (M2).

## Transform and quality
- **Flattening**: turning nested JSON (`details: {username: ..}`) into columns.
- **UTC normalisation**: one clock for every line, no time zones.
- **Tagging / category**: success, failure, token, logout, admin_action.
- **IP hashing (HMAC)**: replace the address with a keyed fingerprint so
  repeated addresses can be grouped without storing the address (M3).
- **Validation rule**: a check every row must pass.
- **Quarantine**: the "check later" tray: failing rows with reason and run ID,
  never in the main table.

## Loading
- **Idempotency**: doing something twice has the same effect as once. Copying
  the same page twice never creates two entries.
- **Event key**: the unique identity of an event, used to detect duplicates:
  Keycloak's own ID, or a hash of its fields if no stable ID exists (M2).
- **Staging table**: a scratch desk where the batch is laid out before copying
  it into the master register.
- **Upsert / `INSERT ... ON CONFLICT`**: PostgreSQL's "insert, but if the key
  already exists do nothing (or update)".
- **MERGE**: one statement that compares a source with a target by key and
  inserts/updates/deletes accordingly. Used in BigQuery (M6).
- **Transaction**: all-or-nothing group of changes (`BEGIN ... COMMIT`). If the
  process dies before `COMMIT`, nothing happened.
- **At-least-once vs exactly-once**: retries mean we may *process* an event
  more than once (at-least-once); idempotent loading makes the *result* look like
  exactly-once.

## Storage
- **Partition**: one register book per day. A table split into child tables by
  a column's range (event date); queries filtering by date read only those books
  (partition pruning), and old days are dropped as whole books.
- **Clustering (BigQuery)**: within each day's book, lines are sorted by realm
  and event type, so a query for one event type reads fewer pages.
- **Data warehouse**: the master register built for reporting, not for
  serving logins.

## Orchestration (Airflow)
- **DAG (Directed Acyclic Graph)**: the clerk's checklist with arrows: steps
  and the order between them, with no loops.
- **Task**: one step in the DAG. **Operator**: a template for a kind of task
  (run Python, run SQL). TaskFlow's `@task` turns a Python function into a task.
- **Schedule**: how often a DAG runs (every 15 minutes, daily).
- **Data interval**: the time window a run is responsible for, e.g.
  `[10:30, 10:45)`. A run for that interval starts *after* 10:45.
- **Logical date**: the start of the data interval, used to name the run.
- **Catchup**: if the scheduler was off for a day, should it create runs for
  every missed interval? (Off by default in Airflow 3.)
- **Backfill**: deliberately running a DAG for a past date range.
- **XCom**: small notes passed between tasks (counts, IDs), never the data
  itself.
- **Retry with backoff**: try again after waiting longer each time.
- **Failure callback**: a function Airflow calls when a task fails (log,
  Slack, email).
- **LocalExecutor**: tasks run as processes on the scheduler's machine.

## Tooling (M0)
- **ADR (Architecture Decision Record)**: a short document of one decision: the
  context, the choice, the rejected alternatives and the consequences.
- **CI**: automatic checks on every push. **Linter** (ruff): finds bugs/style
  issues. **Type checker** (mypy): checks type hints without running code.
- **Editable install** (`pip install -e .`): Python imports the package from the
  repo folder directly.
- **Dataclass / frozen**: a class with generated `__init__`/`__repr__`;
  frozen = read-only after creation.
- **Dependency injection**: pass what a function needs as a parameter
  (`load_settings(env)`) instead of reaching for globals.
- **pytest fixture / parametrize / monkeypatch**: test helpers (see
  `walkthrough/tests/unit/test_config.py.md`).
