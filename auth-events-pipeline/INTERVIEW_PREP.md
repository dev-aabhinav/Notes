# Interview prep: auth-events-pipeline

Status: started in M0, grows every milestone. **No numbers yet**: every
number here must come from `bench/results/` in the project repo. All data in
the project is synthetic.

## Why I built this (the story)
Identity servers produce a constant stream of security-relevant events: every
login, failed password, token refresh and admin change. Security and product
teams want to ask questions of that stream ("who failed to log in 20 times in
five minutes?", "who changed roles yesterday?"), but raw events are nested JSON,
in an API that pages, filters by time and keeps them only for a while. I wanted
to build a pipeline that turns them into **trustworthy tables**: one that
handles re-runs, crashes and late-arriving data correctly, so the numbers
don't change depending on how many times a job ran.

## 30-second version (draft, finalised in M9)
"I built a batch pipeline in Airflow that pulls authentication events from
Keycloak's Admin API every 15 minutes, using a watermark with an overlap window
so late events aren't missed. It flattens and validates them, quarantines bad
rows with a reason, and loads them idempotently into a day-partitioned
PostgreSQL table and BigQuery. The watermark moves in the same transaction as
the load, so crashes and re-runs never create duplicates or lose data. A daily
DAG builds security summaries, and Grafana shows them with pipeline health."

## 2-minute and 10-minute versions
To be written once the pipeline exists (M5+), so they describe real behaviour.

## 2-minute demo script
To be written in M9.

## Likely questions (grows each milestone; target 50 by M9)

### M0: decisions
1. **Why Airflow 3 when most tutorials use 2?** Airflow 2 reached end of life
   on 2026-04-22; I checked Airflow's support table. Core concepts (DAG, task,
   data interval, catchup, backfill) are the same; differences: `execution_date`
   is gone (use `logical_date`/data interval), tasks talk to the API server not
   the metadata DB, and backfills are run by the scheduler.
2. **Why keep logic out of DAG files?** Testability (no Airflow in unit tests),
   scheduler parse speed, and reuse from CLIs and benchmarks.
3. **Why Pandas and not Spark?** Thousands of rows per run; Spark's overhead
   only pays off at far larger volumes. The functions are pure, so moving them
   is straightforward.
4. **Why PostgreSQL and not DuckDB/ClickHouse?** I need real multi-statement
   transactions so the load and the watermark commit together, plus a server
   that Grafana and Airflow share.
5. **Why Grafana over Metabase?** Dashboards as code (provisioned from git),
   reproducible with one compose command.
6. **How do you keep secrets out of a public repo?** One config module, env
   vars, `.env` ignored, secrets have no defaults (fail fast), excluded from
   `repr`, least-privilege service account, GCP key in an ignored folder.

### M1: source and simulator
7. **How did you generate realistic data without real users?** A simulator
   drives Keycloak's real login, refresh, logout and admin endpoints, so
   Keycloak produces every event itself. Identities are synthetic: the `.example`
   email domain and documentation-only IP ranges (RFC 2606/5737). Traffic is
   planned from a fixed seed, with Poisson arrivals.
8. **How does Keycloak's events API page, and what's the trap?** `first`/`max`
   offset paging, default 100 rows, ordered by time only. Events in the same
   millisecond have no defined order, so offset paging can skip or repeat one at
   a page boundary. I saw ties in practice, so I page by time: when a page is
   full, fetch the whole last millisecond, then continue after it.
9. **Are the time filters inclusive?** Both `dateFrom` and `dateTo` are
   inclusive, in epoch milliseconds (or whole UTC days for date strings). My
   windows are half-open `[start, end)`, so I send `dateTo = end - 1`.
10. **Do events have IDs?** Yes: a random UUID assigned once when the event is
    created and stored as the primary key; stable across reads. So I don't need
    to hash fields into a key.
11. **Why can events arrive late?** Keycloak stamps `time` during the request
    but the row becomes visible only when the request's transaction commits.
    An event can appear after later-stamped ones; the overlap window covers this.
12. **Tell me about a problem you hit.** My service account had the right roles
    and still got 401 from the Admin API. Keycloak's fix for CVE-2026-19688
    requires tokens for the Admin API to carry the `kc-admin-api` scope (an
    audience check, as RFC 9700 recommends). The built-in admin client had it,
    which is why my simulator worked and made it confusing. Fix: add the scope to
    my client and pin the hostname, because the audience is derived from it.
13. **How do you know your assumptions about the API are right?** I read the
    source for the exact version and wrote 11 integration tests that assert each
    behaviour against the running server; I re-run them on upgrade.

### M2: incremental extract
14. **Walk me through one extract run.** Window from watermark/interval minus
    a 10-min overlap; page by time with tie requests; every response landed raw
    in its own transaction per stream; the watermark is moved later by the load,
    together with the rows.
15. **Why is the watermark forward-only?** So a backfill of old data can't
    rewind it and make scheduled runs re-read days of events. `GREATEST` in the
    upsert enforces it in the database.
16. **What if a run fails halfway?** Raw pages for that run are either fully
    landed or not (one transaction per stream); the watermark didn't move. A
    retry with the same run id replaces the pages; the next window covers any gap.
17. **How do retries work?** Client: timeouts, backoff with jitter for
    transient errors, `Retry-After`, a single token renewal on 401, immediate
    failure on other 4xx. Scheduler (M5): task-level retries for longer outages.
18. **How did you prove the paging is correct?** Unit tests on 600 real
    recorded events with tie order shuffled on every request, for page sizes
    1 to 1000, plus a test that shows naive offset paging losing events. An
    integration test compares paged vs one unpaged read of a closed window on the
    real server: identical ids, no duplicates.
19. **Why keep raw API responses?** Keycloak expires events after 7 days; raw
    lets me replay a fixed transform, audit what the API sent and debug paging.
20. **How are schema changes applied?** Numbered SQL migrations, recorded in a
    table, applied under an advisory lock so concurrent workers can't race.

### M3: transform, validation, privacy
21. **How do you validate rows before loading?** Rule table; boolean masks;
    failing rows quarantined with every rule id and the original JSON.
22. **Why not drop bad rows or fail the run?** Dropping loses evidence;
    failing blocks the good rows. Quarantine + replay from raw.
23. **How did you pick required fields?** Measured null patterns per event type
    on 1,482 real events; a naive rule would have quarantined all failed logins.
24. **How do you protect IPs?** HMAC-SHA256 with a secret key on the canonical
    address; plain SHA-256 of IPv4 is reversible by brute force.
25. **What's the risk with typed usernames?** Passwords typed into the username
    box. Store only a keyed hash, only for attempts that matched no account.
26. **How do you check the realm without extra permissions?** All events of a
    run must carry the majority realm id; the endpoint is realm-scoped, so a
    mismatch means corruption. Least privilege over an exact check.
27. **How do you keep docs, rules and tests consistent?** A test parses the
    data-quality doc against the rule table; a meta-test requires a bad-event
    case per rule; all recorded real events must pass.

### M4: idempotent load and crash safety
28. **How is the load idempotent?** Stable event key; staging + upsert on
    `(event_date, event_key)`; reloading a run gives 0 inserted, all unchanged.
29. **`DO NOTHING` vs `DO UPDATE`?** `DO UPDATE … WHERE content IS DISTINCT
    FROM`: replays can fix rows; identical re-reads write nothing (no bloat).
30. **How can the watermark never get ahead of the data?** Rows and watermark
    in one transaction; a crash before COMMIT discards both.
31. **How did you prove it?** Exceptions at 4 checkpoints, a process killed with
    `os._exit` mid-load, and a mutation check showing the tests fail when the
    transaction is split.
32. **A bug you found?** psycopg non-autocommit made my "committed" blocks
    savepoints; found with a probe, fixed with autocommit + explicit blocks,
    regression test from a second session.
33. **Why include the date in the primary key?** Partitioned tables enforce
    uniqueness per partition; the date comes from the immutable event time.
34. **How do you count inserts vs updates?** Existing keys counted before the
    upsert + RETURNING; `xmax = 0` is rejected on partitioned tables.

### M5: Airflow scheduling, backfills, alerting
35. **How does a run know which data to read?** It owns Airflow's data
    interval `[start, end)`; the extract window is `[min(watermark, start) -
    overlap, end)`. In Airflow 3 that needs `CronDataIntervalTimetable`
    explicitly; a plain cron string gives zero-length intervals, and my code
    fails such a run loudly.
36. **Why are your DAGs so small?** All logic is plain Python with the
    connection and API client passed in, unit- and integration-tested without
    Airflow; the DAG only maps Airflow's context to those functions.
37. **Why two tasks, extract and load?** A load retry replays the raw pages
    without calling Keycloak's events API again, and the UI shows which step
    failed. Splitting further would need large XComs or more staging tables.
38. **How do secrets reach tasks?** Airflow Connections and a Variable defined
    as `AIRFLOW_CONN_*`/`AIRFLOW_VAR_*` env vars from an untracked `.env`,
    read inside tasks (never at parse time), masked in logs; a secrets backend
    would be the production swap.
39. **What happens when Keycloak is down?** Each task retries 3 times with
    exponential backoff; the final failure alerts (log + webhook) and records
    a failed run; the watermark doesn't move, so the next successful run's
    window covers the missed interval automatically.
40. **How do you backfill?** `airflow backfill create` with a date range; the
    task sees run type `backfill`, ignores the watermark, and the idempotent
    load reports already-loaded rows as unchanged (1,768 in my test, 0
    inserted).
41. **What bug did Airflow reveal?** Two. Airflow passes pendulum datetimes,
    whose subtraction broke my `timedelta` maths (fixed at the boundary). And
    a backfill of a later day pushed the watermark over 14 unloaded hours:
    `GREATEST` stops backwards moves, not forward jumps. Now the watermark
    only moves from a contiguous window; the gap held 866 events, recovered
    by a backfill.
42. **Why `catchup=False`?** The watermark already makes the next run read the
    whole gap after a pause; catchup would create one run per missed 15
    minutes. Deliberate history loads use backfill.
43. **How do you catch events later than the overlap?** A daily maintenance
    DAG reconciles the previous UTC day as a backfill; the idempotent load
    inserts only what's missing.
44. **How would you notice a silent failure (paused DAG, dead scheduler)?**
    The daily health check alerts if a watermark is more than an hour behind.
    For a dead scheduler you'd add an external heartbeat check, since the
    health check itself runs on that scheduler.
45. **How did you install your package into the Airflow image?** `--no-deps`
    so Airflow's constraint-pinned libraries are untouched, then `pip check`
    to fail the build if my version ranges aren't met; the image already had
    pandas, psycopg and requests at compatible versions.
46. **How do you test DAGs in CI?** Build the real image, run pytest inside
    it: no import errors, timetable type and a computed interval, retries,
    timeouts and alert callback on every task. Mutation-checked.

### M6: BigQuery copy
47. **How do you load BigQuery idempotently without MERGE?** The free sandbox
    has no DML, so I replace whole day partitions. A load job writes the
    day's rows to `table$YYYYMMDD` with `WRITE_TRUNCATE`, which replaces that
    partition atomically. Loading the same day twice leaves one copy.
48. **How do you know which days to copy?** A fingerprint per day: md5 over
    every event key and the time it last really changed, in key order. A day
    is copied when its fingerprint differs from the one stored in
    `bigquery_sync_state` after the last successful copy. Late events,
    backfills and failed copies all show up the same way.
49. **What if the BigQuery load fails halfway through a sync?** The
    fingerprint is stored only after the job succeeds and its row count
    matches. Days already done stay done; the failed day and the ones after
    it are copied by the next sync, 15 minutes later. PostgreSQL is already
    loaded, so nothing is lost.
50. **How do you keep BigQuery costs under control?** In the sandbox nothing
    can be charged. Beyond that:
    - load jobs aren't billed as queries;
    - the table is partitioned by day and clustered by realm and event type;
    - it rejects queries without a date filter;
    - my one query has a `maximum_bytes_billed` cap.
    Bytes scanned on real BigQuery: not measured yet.
51. **Why is PostgreSQL the source of truth and not BigQuery?** The upsert,
    the watermark and the quarantine need transactions and row-level
    updates, which the sandbox can't do. Also, sandbox data expires after
    60 days. BigQuery is a derived copy that can always be rebuilt from
    PostgreSQL.

### M7: summaries, suspicious activity, dashboard
52. **Why rebuild summaries instead of updating them incrementally?**
    Incremental counters break three ways:
    - a retried run counts twice;
    - distinct counts can't be added;
    - late events and backfills need their own corrections.
    I delete and re-insert the last 3 days from the fact table in one
    transaction. It's idempotent and catches late data automatically, and it
    takes about 0.04 s at this volume.
53. **Why one REPEATABLE READ transaction?** Loads commit every 15 minutes.
    With one snapshot, all four summary tables are computed from the same
    facts and agree with each other. Readers see the old days or the new
    days, never half a rebuild. A failure rolls everything back (tested).
54. **Why take the advisory lock before the transaction?** If a second
    rebuild waited for the lock inside its own REPEATABLE READ transaction,
    its snapshot would predate the first rebuild's commit. It would then fail
    with a serialization error when deleting rows it can't see. Locking first
    means its snapshot starts after the other one has finished.
55. **How do you detect brute force and password spray?**
    - Brute force: one account fails 10+ times within any 10 minutes. This is
      a window function, `count(*) OVER (... RANGE '10 minutes' PRECEDING)`.
    - Spray: one IP fails on 5+ distinct accounts within any hour. This is a
      self-join, because `COUNT(DISTINCT)` isn't allowed in a window.
    - Both are sliding windows. Fixed buckets let an attack hide across a
      boundary, and a test does exactly that.
56. **Tell me about a false positive you found.** On live data the first
    rule flagged a user with 42 failures, peaking at exactly 10 in 10
    minutes, and all of them were `user_disabled`. It was a resident still
    using an account an admin had disabled. A disabled account fails whatever
    the password, so it isn't guessing. I excluded `user_disabled` from the
    rules, kept those attempts visible in the per-user table, and added a
    regression test that fails without the fix.
57. **How did you choose the thresholds, and are they right?** They sit
    above normal behaviour: in the simulator, a person gives up after at most
    3 wrong passwords. Tests check just below and just above each threshold.
    Over 5 days of synthetic data, normal traffic flagged nothing and all 3
    findings were deliberate attacks. On real traffic I'd tune them against a
    labelled baseline, and I say they are judgment, not measurement.
58. **How does Grafana access the database, and why that way?** It connects
    as `dashboard_reader`. That role has SELECT only, granted table by table,
    and only the non-personal columns of the quarantine table. It has nothing
    on `raw_events` (raw IPs). Its password comes from `.env`, set by the
    migrate step. A leaked dashboard credential can't write anything or read
    raw data.
59. **How do you know the dashboard works?**
    - A test runs every panel's SQL as the read-only role, with Grafana's
      macros expanded. That catches typos, missing columns and missing
      grants.
    - Static tests check the JSON: partition filters, layout, the
      "synthetic data" notice.
    - The live dashboard is screenshotted in a headless browser.
60. **What are the limits of your detection?**
    - Windows don't cross midnight, so an attack split across 00:00 is
      judged as two halves.
    - Detection lags up to about an hour behind events (load every 15
      minutes, rebuild hourly).
    - Days older than 3 need a manual rebuild.
    - There is no alerting on findings yet; that is a natural next step.

61. **How did you prove no event is lost or duplicated?**
    - Not with the pipeline's own counters, because a bug could fool those
      too.
    - A reconcile script reads Keycloak's own event tables (the ground
      truth) and compares them with the warehouse, key by key, per day.
      Every event must be loaded exactly once or quarantined.
    - Comparing sets catches a missing event hidden behind an extra one;
      comparing totals doesn't.
62. **How did you test crash safety on real data?**
    - In a scratch database, a child process loads thousands of real events
      and is killed with `os._exit(9)` at each of four checkpoints,
      including right after the upsert and before the watermark update.
    - After each kill: no rows, no watermark, no staging table. The next
      load completes, the one after changes nothing, and the reconcile is
      clean.
    - `os._exit` skips Python's cleanup, so only PostgreSQL's transaction
      rollback is being tested.
63. **How did you test late data?**
    - I wrote valid events into Keycloak's database with old timestamps,
      after the watermark had passed them.
    - An event 2 minutes before the watermark was caught by the overlap.
    - Events 23 minutes, about 2 days and about 3½ days before were missed,
      by design, and found by the reconcile.
    - A backfill of those windows inserted exactly those events. The
      summaries picked up the day inside the 3-day lookback at the next
      hourly rebuild; the older day needed the manual rebuild.
64. **Why inject bad events into Keycloak instead of the pipeline's input?**
    - It proves the whole path: real API, extract, transform, quarantine,
      load.
    - Copying a real event and breaking one field means exactly one rule
      should fire, so the check compares rule sets exactly.
    - Rules Keycloak itself makes impossible (realm filter, primary key) are
      covered by unit tests, and the docs say which.
65. **Your p95 is from 16 runs. Is that meaningful?**
    - Only as a description of what happened: with nearest rank, p95 of 16
      values is the maximum.
    - Every percentile is printed with `n`, the per-run raw data is saved,
      and the README says "over a 4-hour session" rather than implying more.

## Resume bullets
Not written yet: they will be built only from measured numbers (M8/M9).
