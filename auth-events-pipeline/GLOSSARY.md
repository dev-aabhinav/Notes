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

## Keycloak details (M1)
- **Public / confidential client**: an app that can't keep a secret (kiosk,
  mobile) vs one that can (a server). The pipeline is confidential.
- **Password grant (ROPC)**: app sends username + password to the token endpoint.
  Discouraged for real apps; our simulator uses it to produce LOGIN events simply.
- **Refresh token**: the longer-lived token used to get a new access token
  without the password (REFRESH_TOKEN event).
- **JWT**: the token format: base64 header.claims.signature. Claims include
  `iss` (issuer), `aud` (audience: who the token is for), `sub` (subject).
- **Client scope `kc-admin-api`**: since Keycloak's fix for CVE-2026-19688, the
  Admin API only accepts tokens carrying this scope (it adds the Admin API
  audience). Without it: 401 even with the right roles.
- **Realm import / placeholders**: the realm JSON loaded at first start; `${VAR}`
  inside it is replaced from Keycloak's environment, so secrets stay out of git.
- **Event expiry**: Keycloak deletes stored events after 7 days in our realm, so
  backfills can't reach further back.
- **X-Forwarded-For**: header naming the original client IP behind a proxy;
  trusted only when you control the proxy.
- **RFC 5737 / RFC 2606**: IP ranges and the `.example` domain reserved for
  documentation, never real, so our fake data can't point at real people.

## Extraction
- **Incremental extract**: copy only new pages, not the whole logbook every time.
- **Watermark**: the clerk's bookmark, "copied up to 10:45". Stored in
  `pipeline_state` (M2).
- **Overlap window**: re-reading the last 10 minutes before the bookmark in case
  the guard wrote a line late (M2).
- **Late-arriving event**: a line written in the logbook with an earlier time
  than lines already copied.
- **Pagination (`first`/`max`)**: the guard hands over 100 lines at a time;
  `first` is where to start (offset), `max` how many. Default 100 (verified M1).
- **Offset vs keyset (seek) pagination**: offset = "skip the first 200 lines";
  keyset = "lines after 10:41:07.123". Offset breaks when the order isn't stable
  or rows are inserted mid-read; keyset doesn't. Keycloak sorts by time only, so
  we page by time (ADR 0015).
- **Tie**: two events in the same millisecond. Their order is undefined.
- **Inclusive / half-open window**: Keycloak's `dateFrom`/`dateTo` include both
  ends; our windows are `[start, end)`, so we send `dateTo = end - 1`.
- **Raw landing**: photocopy the pages exactly as received before rewriting
  anything, so you can redo the rewrite later (replay) (M2).
- **Window (extract window)**: `[min(watermark, interval_start) - overlap,
  interval_end)`. Self-heals after failures; backfills read only their own
  interval (ADR 0018, M2).
- **Tie request**: when a page comes back full, ask for *every* event in its
  last millisecond (`max=-1`), then continue from the next millisecond (M2).
- **Event key**: `user:<id>` / `admin:<id>`, or `<stream>:sha256:<hash>` of
  canonical JSON when there's no id. How duplicates are recognised (ADR 0017).
- **Canonical JSON**: JSON written with sorted keys and fixed separators, so the
  same data always gives the same text (and hash).
- **Replay**: rebuild events from `raw_events` instead of asking Keycloak again.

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

## Reliability and the warehouse (M2)
- **Timeout**: the longest the client waits for Keycloak to answer; without
  one, a stuck connection hangs the run forever.
- **Transient error**: one that may succeed on retry (network error, timeout,
  429, 5xx). **Permanent**: 400/403/404, retrying can't help.
- **Exponential backoff**: wait 0.5 s, 1 s, 2 s... between retries, giving the
  server room to recover.
- **Jitter**: a random factor on each wait so many clients don't retry in
  lockstep (the "thundering herd").
- **Retry-After**: a response header in which the server says how long to wait.
- **Client credentials grant**: an app logs in as itself with id + secret and
  gets an access token; no user involved.
- **Migration**: a numbered SQL file that changes the schema; applied once, in
  order, recorded in `schema_migrations`.
- **Advisory lock**: a PostgreSQL lock on a number your app chooses; we use it so
  only one process migrates at a time.
- **Savepoint**: a nested transaction that can be undone without ending the
  outer one.
- **Upsert (`ON CONFLICT ... DO UPDATE`)**: insert, or update if the key exists.
- **`GREATEST`**: SQL "larger of"; makes the watermark forward-only.
- **`jsonb`**: JSON stored parsed, queryable and indexable. psycopg's `Jsonb()`
  sends a Python object as `jsonb`.
- **`timestamptz`**: an absolute instant; displayed in the session's time zone,
  so we convert back to UTC in code.
- **Query parameter (`%s`)**: the value travels separately from the SQL text,
  so it can never be run as SQL (no SQL injection).
- **Recorded fixture**: a real API response saved to a file and replayed in unit
  tests.
- **Fake**: a working, simplified stand-in (our `FakeKeycloak`) as opposed to a
  mock that only records calls.

## Transform, quality and privacy (M3)
- **Staging (lenient)**: the rough copy: pull fields into columns; anything
  unreadable becomes NA instead of raising.
- **Validation rule**: a named check returning True for failing rows; failing
  rows go to quarantine with every failed rule id.
- **Quarantine**: the "check later" tray (`quarantine_events`): the event as
  received + reasons; fixed and replayed, never silently dropped.
- **Boolean mask**: a True/False column used to select rows in pandas.
- **Nullable dtypes**: pandas `"string"` and `"Int64"` keep missing values as
  `pd.NA` instead of turning columns into floats or mixing None/NaN.
- **Allow-list vs deny-list**: keep only named fields vs drop named fields.
  Allow-lists are safe by default when new fields appear.
- **HMAC**: a hash mixed with a secret key; deterministic for the key holder,
  irreversible by brute force for everyone else.
- **Pseudonymisation**: replacing an identifier with a stable code that can only
  be linked back with extra information (the key); still personal data.
- **Canonical form (IP)**: one standard spelling of an address, so it always
  hashes the same.
- **Domain separation**: a purpose label mixed into a hash so two uses of the
  same text never produce the same output.
- **User lookup**: Keycloak user id → username, refreshed each run; service
  accounts and deleted users are missing from it.
- **Docs-as-tests**: a test that parses documentation and compares it to code.
- **Meta-test**: a test about the tests (every rule has a bad-event case).
- **GIN index**: PostgreSQL index over the elements of an array or JSON value;
  makes `rule_ids @> ARRAY['invalid_ip']` fast.

## Loading and crash safety (M4)
- **Idempotent load**: loading the same data again changes nothing (copying a
  page twice never makes two entries).
- **Upsert with `IS DISTINCT FROM`**: insert new keys; update existing ones only
  if their content really changed; skip identical ones.
- **`IS DISTINCT FROM`**: NULL-safe inequality (NULL vs NULL = not distinct).
- **MVCC / dead tuple**: PostgreSQL writes a new row version on every UPDATE;
  the old one is dead until VACUUM. Needless updates = bloat.
- **Staging table**: a scratch table (here `TEMP … ON COMMIT DROP`) where a
  batch is bulk-loaded before being merged into the real table.
- **`COPY`**: PostgreSQL's bulk-load protocol; much faster than many INSERTs.
- **Declarative partitioning / partition pruning**: a parent table whose rows
  live in child tables by value (one per day); queries read only the matching
  children.
- **Default partition**: catches rows no other partition accepts.
- **Atomic watermark**: the bookmark moves in the same transaction as the rows.
- **Autocommit mode**: each statement commits by itself; explicit transaction
  blocks group statements. Without it, psycopg opens an implicit transaction
  and nested blocks become savepoints.
- **Savepoint**: a point inside a transaction you can roll back to; it does not
  commit anything.
- **Fault injection**: causing failures on purpose (exceptions at named
  checkpoints, killing the process) to prove recovery.
- **Mutation check**: breaking the code on purpose to confirm a test fails.
- **Run metrics (`pipeline_runs`)**: one row per run: status, attempt, counts,
  watermarks, timings, error.

## Scheduling and operations (M5)
- **Data interval**: the time range an Airflow run owns, `[start, end)`; the
  run for 10:30–10:45 is created at 10:45. *Logical date* = the start.
- **Timetable**: decides when runs happen and their intervals.
  `CronDataIntervalTimetable` = intervals between cron ticks (used for the
  15-minute DAG); `CronTriggerTimetable` = a point in time, start == end
  (Airflow 3's default for a cron string; used for the daily maintenance DAG).
- **TaskFlow (`@dag`, `@task`)**: write tasks as Python functions; calling one
  inside the DAG declares a dependency and passes its return value via XCom.
- **XCom**: a small value passed between tasks, stored in Airflow's database.
  Counts, not data.
- **DAG parsing**: the DAG processor imports each DAG file often to learn its
  structure; top-level code must be cheap and must not read secrets.
- **Run type**: `scheduled`, `manual`, `backfill`, ...; backfill runs ignore
  the watermark here.
- **`airflow backfill create`**: Airflow 3's way to run a DAG over a past
  range; the scheduler creates and runs one run per interval.
- **catchup**: whether Airflow creates runs for every missed interval since
  `start_date` (off here: the watermark refills gaps).
- **`max_active_runs`**: how many runs of one DAG may run at once (1 here).
- **Exponential backoff**: each retry waits longer (1 → 2 → 4 minutes).
- **`on_failure_callback`**: a function Airflow calls after the final failed
  try; here it sends the alert.
- **Incoming webhook**: a secret URL that posts a JSON message into a chat
  channel (`{"text": ...}`).
- **Airflow Connection / Variable**: Airflow's stores for credentials and
  settings; `AIRFLOW_CONN_<ID>` / `AIRFLOW_VAR_<KEY>` env vars define them
  without the database.
- **Fernet key**: symmetric key Airflow uses to encrypt secrets stored in its
  database.
- **LocalExecutor**: the scheduler runs task processes on its own machine.
- **Task Execution API (Airflow 3)**: tasks report to the api-server over
  HTTP with short-lived JWTs instead of writing to the metadata DB.
- **pendulum**: the datetime library Airflow uses; its `DateTime` is a
  `datetime` subclass whose arithmetic differs (the M5 bug).
- **Constraints file**: the exact library versions an Airflow release was
  tested with; install extra packages with `--no-deps` so they stay intact.
- **`.airflowignore`**: regex list of files in the DAGs folder Airflow must
  not parse.
- **DAG integrity (import) test**: parse all DAGs in CI and assert no import
  errors plus key settings.
- **Reconciliation**: periodically re-processing a wider range (yesterday) to
  catch what the fast path missed; safe because the load is idempotent.
- **Freshness / data lag**: how far behind "now" the newest loaded data is;
  the health check alerts above 1 hour.
- **Retention**: how long data is kept; raw and quarantine 30 days.
- **Contiguous watermark rule**: a window may move the watermark only if it
  starts at or before it (never across a gap, ADR 0025).
- **Runbook**: the operator's manual: symptoms → actions.

## Cloud warehouse (M6)
- **BigQuery**: Google's serverless, columnar warehouse. Outside the sandbox
  you pay for storage and for bytes scanned by queries.
- **BigQuery sandbox**: BigQuery without a billing account. It is free and
  nothing can be charged, but it has no DML (no INSERT/UPDATE/DELETE/MERGE)
  and no streaming, tables and partitions expire after 60 days, and storage
  has a lifetime limit of 10 GiB.
- **DML** (data manipulation language): statements that change rows:
  `INSERT`, `UPDATE`, `DELETE`, `MERGE`. DDL (`CREATE TABLE`) changes
  structure.
- **MERGE**: one statement that inserts new keys and updates existing ones
  from a source table. The warehouse version of `INSERT ... ON CONFLICT`.
- **Load job**: a BigQuery job that ingests a file. Batch loads are not
  billed as queries and work in the sandbox.
- **Write disposition**: what a load does to existing data. `WRITE_APPEND`
  adds rows; `WRITE_TRUNCATE` replaces the destination.
- **Partition decorator**: `table$YYYYMMDD`, one day's partition named as
  the destination of a job, so `WRITE_TRUNCATE` replaces only that day.
- **Partition pruning**: the engine skips partitions a filter excludes, so a
  one-day query reads (and bills) one day.
- **`require_partition_filter`**: a table option that rejects queries
  without a filter on the partition column.
- **Clustering**: rows inside each partition sorted by chosen columns
  (`realm, event_type`), so filters on them read fewer blocks.
- **`maximum_bytes_billed`**: a per-query cap. BigQuery refuses the job
  instead of billing more.
- **NDJSON**: newline-delimited JSON, one object per line. A common load
  format.
- **Service account / key file**: a non-human Google identity, and a JSON
  file holding its private key. It is a secret: keep it in the git-ignored
  `secrets/` folder.
- **Fingerprint (of a day)**: a hash over every key and its last-change time.
  It changes exactly when the day's content changes; used to decide which
  days to copy.
- **Change data capture (CDC)**: detecting what changed in a source so only
  that is propagated. The per-day fingerprint is a very small form of it.
- **REPEATABLE READ**: an isolation level where all queries in a transaction
  see one snapshot.
- **Session-level advisory lock**: `pg_advisory_lock` held until unlock or
  disconnect, across transactions (unlike the `_xact_` kind).
- **`AirflowSkipException`**: ends a task as *skipped*, which doesn't fail the
  run.

## Summaries, detection and dashboards (M7)
- **Summary / aggregate table**: small precomputed totals that a dashboard
  reads instead of scanning the fact table on every refresh.
- **Grain**: what one row represents (one UTC hour; one user on one day).
- **Lookback rebuild**: delete and recompute the last N days from the facts
  on every run; idempotent, and it picks up late data automatically.
- **REPEATABLE READ**: isolation level where the whole transaction sees one
  snapshot; four summary tables computed in it agree with each other.
- **Serialization failure**: the error REPEATABLE READ raises when you change
  a row someone changed after your snapshot.
- **Window function**: a calculation over related rows that keeps each row
  (`count(*) OVER (PARTITION BY ... ORDER BY ...)`).
- **Window frame (`RANGE ... PRECEDING`)**: which related rows count, by
  value (time) rather than by row position (`ROWS`).
- **Sliding window vs fixed bucket**: "any 10 minutes" vs "10:00-10:10";
  attacks can hide across bucket edges.
- **Self-join**: a table joined to itself, used here for distinct counts in a
  sliding window, which window functions can't do.
- **CTE (`WITH`)**: a named step inside one SQL statement.
- **`count(*) FILTER (WHERE ...)`**: a conditional count inside GROUP BY.
- **`IS DISTINCT FROM`**: a NULL-safe "not equal".
- **Brute force**: many passwords against one account.
- **Password spray**: one password against many accounts, from one source;
  invisible per account, visible per IP.
- **False positive**: an alert on harmless behaviour (here, a disabled
  account still being used).
- **Threshold**: the count at which a rule fires; tested just below and just
  above.
- **Role / GRANT / column privilege**: PostgreSQL's users, the permissions
  given to them, and permissions limited to listed columns. Deny by default.
- **Least privilege**: give each component only the access it needs
  (Grafana: SELECT on chosen tables).
- **SCRAM-SHA-256**: how PostgreSQL stores passwords (a salted hash, never
  the password).
- **Grafana provisioning**: data sources and dashboards created from files at
  startup: configuration as code.
- **Stat / time series / table panel**: Grafana's big-number, chart and
  table visualisations.
- **Grafana macro (`$__timeFilter`)**: placeholder Grafana replaces with the
  time picker's range.
- **Compose profile**: a service that `docker compose up` skips; run it by
  name.
- **Mutation testing (by hand)**: break the code on purpose and check a test
  fails; proves the tests can catch that bug.

## Measurement (M8)
- **Ground truth**: an independent record of what really happened, here
  Keycloak's own event tables. Compare against it instead of trusting the
  pipeline's counters.
- **Reconciliation**: comparing two copies key by key (as sets), not just
  totals. Equal totals can hide one missing and one extra.
- **p50 / p95 / max**: the typical value, a bad-but-normal value, the worst
  seen. **Nearest rank**: p95 of 16 values is the 16th; say `n` with every
  percentile.
- **Load latency**: time from an event happening to it being queryable;
  dominated here by the 15-minute schedule, not by processing.
- **Fault injection**: making something fail on purpose (kill the process at
  a checkpoint, write a broken event) to prove the recovery path works.
- **Scratch database**: a throwaway copy of the schema for an experiment, so
  live data is never touched.
- **Spike**: a burst of traffic far above normal (here 10× for 10 minutes),
  used to measure peak rows per run.
- **Partition pruning**: the planner skipping partitions the WHERE clause
  rules out; shown with EXPLAIN.

## Detection quality and design (M9)
- **False positive / false alarm**: an alert on harmless behaviour. Here,
  ordinary typos during a spike.
- **Recall vs precision (plain words)**: "did we catch the real attacks?"
  vs "were our alarms real?" A detector is judged on both.
- **Simulation artefact**: a result caused by an unrealistic test input,
  not by the system under test. Fix the input, not the system.
- **Regression test**: a test that reproduces a bug that was found, so it
  can't come back. Here it asserts the old shape fails *and* the new one
  passes.
- **Ground-truth labels**: knowing what really happened (the session log
  says when attacks ran), so findings can be scored without trusting the
  detector.
- **System design write-up**: requirements → design → correctness →
  measured performance → failure modes → scaling directions → trade-offs.
- **Event-listener SPI**: Keycloak's plug-in hook that runs code on every
  event. It is the "push" alternative to polling the events API.

## Deployment (M9, demo VM)
- **cloud-init / user data**: first-boot instructions that a cloud VM runs
  once.
- **Always Free (Oracle)**: resources that are not billed within fixed
  limits. A1 Arm: 2 OCPUs and 12 GB (checked 2026-12-24).
- **Bind address**: the IP a server listens on. 127.0.0.1 means this
  machine only; 0.0.0.0 means every interface.
- **SSH tunnel (`-L`)**: forwards a local port through SSH to a port on the
  server, so private services feel local.
- **Anonymous viewer**: Grafana access without an account, limited to the
  Viewer role.
- **`statement_timeout`**: PostgreSQL cancels any statement running longer.
- **Idempotent setup script**: running it again gives the same result.

## Docker (M1)
- **Image / container / volume**: template / running instance / storage that
  survives the container.
- **Compose**: one YAML file describing all services; `docker compose up -d`.
- **Service name DNS**: containers reach each other by service name
  (`http://keycloak:8080`).
- **Healthcheck / depends_on service_healthy**: start a service only when the one
  it needs is actually ready.
- **Build context / .dockerignore**: files Docker may copy when building; the
  ignore file keeps secrets out of images.

## Simulation and testing (M1)
- **Poisson process**: random independent arrivals at an average rate; gaps are
  exponentially distributed.
- **Seed**: the starting value of a random generator; same seed, same sequence.
- **Plan / execute split**: decide what to do (pure, testable), then do it.
- **Protocol (structural typing)**: "anything with these methods"; lets a fake
  replace the real client in tests.
- **Thread pool / Future**: a few worker threads running submitted jobs; a Future
  holds a job's result (or exception) once it's done.
- **Integration test**: tests real components together (needs the Docker
  stack); marked `integration`.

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
