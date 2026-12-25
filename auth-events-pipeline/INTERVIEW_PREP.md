# Interview prep: auth-events-pipeline

Status: final (M9). Every number here comes from `bench/results/` in the
project repo, measured on one machine (4 vCPU, 15.7 GiB RAM) with synthetic
data. Say "synthetic" whenever you quote a number.

## Why I built this (the story)
Identity servers produce a constant stream of security-relevant events:
every login, failed password, token refresh and admin change. Security and
product teams want to ask questions of that stream:
- "Who failed to log in 20 times in five minutes?"
- "Who changed roles yesterday?"

But the raw events are nested JSON, behind an API that pages, filters by
time and keeps them only for a week. I wanted to build a pipeline that turns
them into **trustworthy tables**: one that handles re-runs, crashes and
late-arriving data correctly, so the numbers don't depend on how many times
a job ran. Then I wanted to **prove** it with measurements, not assert it.

The measuring paid off twice:
- It confirmed the guarantees: 0 duplicates and 0 missing events, checked
  key by key against Keycloak.
- It found a real problem: under a traffic spike my brute-force rule raised
  24 false alarms. I traced the cause to how the simulator modelled spikes,
  fixed it with a regression test, and re-measured.

## 30-second version
"I built an Airflow pipeline that copies authentication events from
Keycloak every 15 minutes into a day-partitioned PostgreSQL warehouse, with
an optional BigQuery copy. It reads from a watermark with a 10-minute
overlap, validates every row into a quarantine table, and upserts with the
watermark in the same transaction. I proved it: over a 4-hour synthetic
session, all 44,172 Keycloak events were loaded once or quarantined, with 0
duplicates. Killing the load at every checkpoint kept nothing. An hourly job
builds summaries and brute-force and spray detection on a Grafana
dashboard."

## 2-minute version
1. **Problem.** Keycloak keeps auth events for 7 days, behind a paging API.
   I want them permanent, exactly once, and queryable.
2. **Extract.**
   - Every 15 minutes, Airflow reads from the stored watermark minus 10
     minutes, paging by time.
   - It stores every raw page, so I can replay any run without asking
     Keycloak again.
3. **Transform.**
   - pandas: UTC times, usernames, categories, and IPs replaced by a keyed
     hash.
   - 16 validation rules; a bad row goes to quarantine with every rule it
     broke.
4. **Load.**
   - Staging, then `INSERT ... ON CONFLICT` into a table partitioned by day,
     keyed by Keycloak's event id.
   - The watermark moves in the same transaction. A crash keeps both or
     neither, and the overlap's re-reads come back as "unchanged".
5. **Reports.** An hourly DAG rebuilds the last 3 days of summaries, so late
   events count. Brute-force and spray rules use sliding windows. Grafana
   reads through a SELECT-only role.
6. **Proof.**
   - A reconcile script compares the warehouse with Keycloak's own tables,
     key by key.
   - 4-hour session: 44,172 events, 0 duplicates, 0 missing.
   - Killed at 4 checkpoints: nothing kept.
   - Late events: inside the overlap, picked up automatically; beyond it,
     found and backfilled.
   - Normal runs take about 1.4 s, spike runs about 2.6 s (p50).
7. **Lesson.** Measuring found 24 false brute-force alerts under spikes,
   caused by the simulator's spike shape. Fixed with a regression test and
   re-measured.

## 10-minute version (outline; draw the diagram first)
1. **Diagram** (1 min): Keycloak → extract → `raw_events` → transform →
   quarantine / staging → fact (day partitions) → summaries → Grafana;
   BigQuery copy on the side; Airflow around it.
2. **The extract window** (1.5 min):
   - Why a watermark: so each run knows where to resume.
   - Why an overlap: Keycloak can commit an event after its timestamp.
   - Why the watermark never jumps a gap: I found that bug myself in M5.
     866 events were missing and I backfilled them; ADR 0025.
3. **Exactly once** (2 min):
   - The event key, `ON CONFLICT ... WHERE content IS DISTINCT FROM`, and
     one transaction with the watermark.
   - Show the crash test: `os._exit(9)` at 4 checkpoints on 6,586 real
     events, nothing kept.
4. **Data quality** (1 min): 16 rules, quarantine with all reasons, and 50
   injected bad events all caught with exactly the expected reasons.
5. **Late data** (1 min):
   - The overlap catches up to 10 minutes.
   - The reconcile finds anything later, and a backfill loads exactly the
     missing events.
   - The summaries' 3-day lookback; a manual rebuild for older days.
6. **Detection** (1.5 min):
   - Sliding-window SQL for brute force and spray.
   - The false positive from disabled accounts (M7).
   - The spike false positives (M8) and their fix (M9). How I tell a
     detection problem from a simulation problem.
7. **Operations** (1 min): retries and webhook alerts, the maintenance DAG,
   the RUNBOOK, `pipeline_runs` metrics, CI with unit, DAG and integration
   tests.
8. **Scale** (1 min, from SYSTEM_DESIGN.md):
   - Push via an event-listener SPI and a queue instead of polling.
   - BigQuery as the primary store.
   - Streaming windows for real-time detection.
   - Say clearly that scale was not measured.

## 2-minute demo script
With the stack running (`docker compose up -d`) and the 4-hour session data
loaded:
1. **(15 s) README "Measured results"**: "Every number here has a dated raw
   output in `bench/results/`; the data is synthetic."
2. **(25 s) Airflow, http://localhost:8081**:
   - `auth_events_incremental`: a run every 15 minutes, extract → load,
     `sync_bigquery` skipped because BigQuery isn't configured.
   - Open the `load` task of one run, XCom tab: the counts it returned
     (inserted, unchanged, quarantined).
3. **(30 s) Grafana, http://localhost:3000, "Auth events" dashboard**:
   - Logins per hour, with the spikes visible.
   - Minutes behind.
   - Suspicious activity: the brute-force and spray findings.
   - The "synthetic data" note.
4. **(30 s) Terminal:**
   ```bash
   PYTHONPATH=. .venv/bin/python -m bench.m8.reconcile
   ```
   One line per day, then `RESULT: OK`: "This compares the warehouse with
   Keycloak's own tables, key by key."
5. **(20 s) Terminal:**
   ```bash
   docker compose run --rm pipeline run --backfill --start <hour> --end <hour+1> --run-id demo-rerun
   ```
   "Same hour again: 0 inserted, everything unchanged. That's idempotency."

A recorded version is `docs/demo.gif` in the project repo.

## Likely questions (75)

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

66. **Your detection raised 24 false alarms. How did you find the cause?**
    - First I checked where they were. Every false finding's peak 10-minute
      window overlapped a spike; none was outside one. So it was about the
      traffic, not about these accounts.
    - Then I read the simulator: a spike made the same 60 people log in 10×
      as often, about 33 visits each in 10 minutes. Ordinary typos added up
      to 10 failures.
    - Real spikes are more people. I fixed the simulator, not the rule.
67. **Why not just raise the threshold?** That fits the detector to the
    test data and weakens detection of slower guessing. The traffic shape
    was the bug. I kept the rule and changed the unrealistic input.
68. **How do you know the fix worked?**
    - A regression test over 20 seeds: the old shape crosses the threshold
      every time (11–19 failures for the worst person), the new one never
      does (5–8).
    - The same 4-hour session with the same seeds: 0 false findings
      instead of 24, with the same 4 of 5 attacks flagged.
    - The measuring tool itself reproduces the 24 on the old session, which
      shows it measures what it claims.
69. **One attack was never flagged. Why is that acceptable?** It targeted an
    account the simulator had already disabled. Keycloak answered
    `user_disabled` 41 times; the account can't be broken into. The rule
    excludes those failures on purpose, because counting them was itself a
    false positive in M7. The failures still show per user on the
    dashboard.
70. **How would this scale to millions of events a day?**
    - I didn't measure that, so no numbers.
    - The first bottleneck is polling Keycloak's REST API. I'd switch to an
      event-listener SPI pushing to a queue.
    - The idempotent load (event key, `ON CONFLICT`, partitions) doesn't
      care where rows come from.
    - Then: BigQuery as the primary store, which already replaces whole day
      partitions; chunked or distributed transforms; and streaming windows
      for real-time detection. Details in `docs/SYSTEM_DESIGN.md`.

71. **How is the demo deployed?**
    - One free Oracle Arm VM.
    - A cloud-init script clones the repo, generates every secret on the VM
      and runs the same Compose file.
    - Only Grafana is public: read-only, anonymous, every login method off.
    - Admin consoles listen on localhost and I reach them over an SSH
      tunnel. (ADR 0029)
72. **Why not just a firewall rule?** Docker's published ports are NAT
    rules evaluated before ufw, so a ufw deny doesn't protect them. I bind
    to 127.0.0.1 by default, on laptops too.
73. **Anyone can view the dashboard. Can they hurt the warehouse?**
    - A Grafana viewer can send raw SQL through the data source.
    - The role is SELECT-only on summary tables (no raw IPs), with a 5 s
      statement timeout and 10 connections at most.
    - I tested it: a 30-second query was cancelled at 5.0 s, and `raw_events`
      was denied.
74. **How do you handle secrets on the server?** Generated there by a
    standard-library script, written with mode 600 from the first byte, and
    never overwritten, because PostgreSQL keeps the password it was
    initialised with.
75. **What did you verify, and what not?**
    - Verified locally with the same Compose version Ubuntu ships: exposure,
      auth refusals, query limits, a fresh install loading data, and arm64
      builds under emulation.
    - Not verified: a real Oracle VM. I say that rather than claim it.

## Resume bullets
Built only from measured runs (`bench/results/` in the project repo, 2026-12-23,
one 4 vCPU machine, synthetic data). Pick 3–4; say "synthetic load test" if
asked.

- Built an Airflow 3 pipeline that extracts Keycloak authentication events
  every 15 minutes (watermark + 10-minute overlap) into a day-partitioned
  PostgreSQL warehouse. In a 4-hour synthetic load test, all 44,172 events
  were loaded exactly once or quarantined: 0 duplicates and 0 missing,
  verified event by event against the source.
- Made loads crash-safe by committing rows and the watermark in one
  transaction. Killing the loader with `os._exit` at 4 checkpoints on 6,586
  events left no partial data, and re-running a window inserted 0 rows.
- Handled 10× traffic spikes in 2.6 s per 15-minute run (p50, about 5,600
  new rows), against 1.4 s normally. Backfilled 11,805 events over 5 days in
  under 2.6 s. Validation quarantined 50 of 50 injected bad events with the
  exact rule.
- Wrote sliding-window SQL detection for brute-force and password-spray
  attacks, shown on a provisioned Grafana dashboard. Load testing exposed 24
  false alerts caused by an unrealistic traffic model. I fixed the simulator
  with a regression test and re-measured: 0 false alerts, with every attack
  on an enabled account still caught.
