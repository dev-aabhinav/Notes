# M7 summary: summaries, suspicious activity and the dashboard

Date: 2026-12-23. All data is synthetic.

## What was built and why
**Plain English.** The register (`fact_auth_events`) now has a **warden's
report**:
- logins per hour;
- who keeps failing;
- what the staff changed;
- a **red list** of suspicious behaviour.

Every hour the warden tears out the last 3 days of the report and rewrites
them from the register books. A late entry lands in the right day, and
rewriting twice gives the same report. A **notice board** (Grafana) in the
hall shows it. Whoever pins things on the board can read the register but
holds no pen, and can't open the drawer of raw scribbles with real
addresses.

```mermaid
flowchart LR
    SIM["simulator<br/>+ spray mode"] --> KC[Keycloak]
    KC --> D1["DAG 1, every 15 min<br/>extract → load"]
    D1 --> F[(fact_auth_events)]
    F --> D2["DAG 2, hourly :07<br/>rebuild last 3 days<br/>one REPEATABLE READ txn"]
    D2 --> S[(summary_logins_hourly<br/>summary_user_failures_daily<br/>summary_admin_actions_daily<br/>suspicious_activity)]
    S -->|dashboard_reader, SELECT only| G[Grafana 13.4.1<br/>provisioned dashboard]
    F -->|live tiles, 24 h| G
```

1. **A spray scenario in the simulator.** `--mode spray`: one attacker IP,
   one wrong password on each of 15 accounts. Brute force already existed.
   The spray is the attack that a per-account view can't see.
2. **Migration 005.** It creates:
   - four summary tables, all keyed by `event_date` first;
   - CHECK constraints, for example that an hour belongs to its day and
     that the rate is between 0 and 1;
   - the role `dashboard_reader`, with SELECT granted table by table, only
     safe columns of the quarantine table, and nothing on `raw_events`.
3. **The rebuild** (`pipeline/summaries.py` and `sql/summaries/*.sql`):
   - a session advisory lock (7_201_004), taken before the transaction;
   - one REPEATABLE READ transaction;
   - per table, `DELETE` the days, then `INSERT ... SELECT` from the facts.
4. **Two rules, both with sliding windows:**
   - **brute force:** 10+ failures on one account within any 10 minutes (a
     window function);
   - **password spray:** 5+ accounts from one IP within any hour (a
     self-join, because `COUNT(DISTINCT)` can't be a window function).
   - `succeeded_after` marks a brute force followed by a successful login.
5. **DAG 2** `auth_events_daily_summary`: hourly at :07 UTC, one task, no
   catchup, one run at a time.
6. **Grafana**, provisioned entirely from files:
   - the data source (read-only role, password from `.env`);
   - a folder;
   - a 13-panel dashboard with 12 SQL queries, saying the data is synthetic;
   - no calls home.
7. **A CLI service** `pipeline` (Compose profile `cli`): any pipeline command
   inside the stack with settings from `.env`. The M6 RUNBOOK commands, which
   didn't work, were fixed.
8. **Tests:**
   - 15 integration tests for summaries, rules, rebuild semantics and the
     role;
   - 13 tests that run every panel query as the role;
   - unit tests for the module, the dashboard JSON and the config;
   - one DAG test.

## Problems hit and how they were solved
1. **A false positive on live data.**
   - The first rebuild flagged `leela.singh92` as brute force: 42 failures,
     peak exactly 10 in 10 minutes.
   - The breakdown showed every failure was `user_disabled`. An admin had
     disabled the account on Dec 19 and the simulated resident kept trying.
   - A disabled account fails *whatever the password*, so this isn't
     guessing.
   - **Fix:** the rules ignore `user_disabled`, which stays visible in the
     per-user table. I wrote the regression test first and watched it fail,
     then made the fix. Mutation 6 confirms the test catches it.
   - The same change explains why the spray finding shows 13 accounts, not
     15: two of the sprayed accounts were disabled.
2. **The first time-zone mutation was invalid.**
   - I replaced only the SELECT's `date_trunc`, which broke the GROUP BY and
     failed *every* test. That proves nothing.
   - Re-done on both occurrences, only the hourly test failed, with hours at
     09:30 UTC instead of 10:00.
   - Lesson: a mutation must keep the code valid, or it tests the wrong
     thing.
3. **`docker compose exec airflow-scheduler python -m pipeline ...` doesn't
   work.**
   - The Airflow containers hold secrets as Airflow Connections, which only
     the DAGs read.
   - My first bench rebuild silently produced nothing, because I had hidden
     stderr. The summary totals then disagreed with the fact table (3,704 vs
     4,777), which exposed it.
   - The M6 RUNBOOK had the same broken command for `bigquery-sync`.
   - **Fix:** the `pipeline` CLI service; RUNBOOK and M6 notes corrected.
   - Lesson: never hide stderr in an evidence script.
4. **Dashboard rendering.**
   - The first screenshot showed empty charts. The Grafana API returned rows
     for them, so it was the screenshot timing, not the queries.
   - Fixed with a taller viewport and a longer wait.
   - The screenshot also showed:
     - dates rendered as midnight timestamps (fixed with `::text`);
     - truncated columns (fixed with width overrides);
     - straight lines drawn across the day the stack was down (fixed with
       `insertNulls`: a gap over 2 hours breaks the line).
5. **Roles are cluster-wide.**
   - The test database shares the PostgreSQL server with the live
     warehouse, so migration 005 must tolerate an existing role (the
     `DO $$ IF NOT EXISTS` block).
   - The password test uses a throwaway role, so it never touches the live
     one.
6. **The rebuild could fail when two runs overlapped.** Under REPEATABLE
   READ, a rebuild that waited for the lock *inside* its transaction would
   hold a stale snapshot and hit a serialization error. So the lock is taken
   before the transaction starts.

## Verified results (2026-12-23, 4 vCPU / 15 GiB, Docker 29.9.3; `bench/results/2026-12-23-m7-summaries/`)
| Check | Result |
|---|---|
| Tests | 235 unit passed (1 skipped), 91 integration passed (1 skipped), 9 DAG tests passed in the image; ruff, format and mypy clean; CI green (python and dags jobs) |
| Migration | `005_summaries.sql` applied at 09:56:31Z; `dashboard_password_set: true` |
| Attacks | brute-force at 09:57:55Z (40 wrong + 1 right); spray at 09:58:56Z (15 accounts, 112.4 s) |
| DAG 2 | scheduled 10:07 run and a manual run: success; 3-day rebuild 0.036 s in the task |
| All 5 days rebuilt 3 times by CLI | identical row counts each time; 0.041–0.043 s |
| Findings | 3, all deliberate attacks: Dec 19 brute force (the M1 survey's run), Dec 23 brute force on rohan.rao32 (peak 45 in 10 min, then logged in), Dec 23 spray (13 accounts from one IP) |
| False positives on normal traffic | 0 over 5 days (10,696 synthetic events), with the final rules |
| Consistency | hourly summary totals = fact rows: 4,777 = 4,777 |
| Role | reads 10,696 fact rows; `permission denied for table raw_events` |
| Grafana | `/api/health` ok, 13.4.1; every panel rendered in Chromium; screenshot saved |
| Mutations | 6 deliberate bugs (2-argument date_trunc, whole-day window, no spray window, lock never released, no DELETE, `user_disabled` counted): each failed at least one test |

**Not measured yet:**
- rebuild time at larger volumes;
- dashboard query times.
Those belong to M8. The timings above are single functional runs, not
performance measurements.

## Key decisions and trade-offs
- **Rebuild over incremental.**
  - Gains: correct by construction (idempotent, late data, distinct
    counts).
  - Cost: recomputing 3 days each hour, 0.04 s here. At much larger volumes
    I'd rebuild only the days that changed (the M6 fingerprint idea) or
    shrink the hourly rebuild to today.
- **Hourly refresh of daily-grain tables.**
  - Gains: today's numbers appear during the day, and attacks surface
    within about an hour.
  - Cost: a few milliseconds of database work 24 times a day.
- **Sliding windows.**
  - Gains: an attack can't hide across a bucket edge.
  - Cost: a self-join for the spray rule, which is fine because failures
    are a small share of events and there is an `(ip_hash, event_time)`
    index.
- **Per-day rules.** Simpler, but an attack across midnight is split.
  Documented, not hidden.
- **Thresholds as code constants.** They are reviewed in git and passed as
  parameters, so they are easy to change and to test at the boundary. They
  are judgment, tuned against the simulator, and the docs say so.
- **A read-only role with explicit grants.** It is least privilege and deny
  by default: a future table stays invisible until granted. The password
  lives outside git and is set on every `migrate`.
- **The dashboard as code** (`allowUiUpdates: false`). Panel tweaks need a
  commit, but what runs always matches git.
- **Live tiles from the fact table, charts from the summaries.**
  - The tiles show "the last 24 hours", which doesn't match calendar days,
    and they are cheap with a partition filter.
  - The charts use the rebuilt report.

## How to run it
```bash
docker compose up -d --build          # migrate applies 005 and sets the role's password
# Grafana: http://localhost:3000 (login: GRAFANA_ADMIN_* from .env)
docker compose run --rm simulator run --mode brute-force --minutes 1 --success
docker compose run --rm simulator run --mode spray --minutes 2
# after the next 15-minute load, either wait for :07 or rebuild now:
docker compose run --rm pipeline summaries --days 3
pytest && pytest -m integration
```

## 10 interview questions with model answers
1. **What does the summary layer do, in one sentence?**
   Every hour it deletes and re-inserts the last 3 days of four summary
   tables from the fact table, in one transaction, so the dashboard reads
   small, consistent, late-data-aware numbers.
2. **Why not update the summaries incrementally?**
   - Retries double-count.
   - Distinct counts can't be added.
   - Late events and backfills need corrections.
   Rebuilding a few days is idempotent and cheap: 0.04 s here.
3. **Why REPEATABLE READ?**
   - One snapshot for the whole rebuild, so the four tables agree even
     while loads commit.
   - Readers see either the old or the new days.
   - A failure rolls back everything, which is tested by forcing a division
     by zero in the last table.
4. **Why is the lock outside the transaction?**
   - A waiter inside REPEATABLE READ would keep a snapshot from before the
     other rebuild committed.
   - Deleting rows that rebuild inserted would then raise a serialization
     failure.
   - Locking first makes rebuilds queue cleanly.
5. **Explain the brute-force rule.**
   - Per account and day, `count(*) OVER (ORDER BY event_time RANGE '10
     minutes' PRECEDING)` gives, for every failure, the failures in the 10
     minutes before it.
   - The account is flagged if the maximum reaches 10.
   - It is a sliding window, so 5 at 10:06–10:09 plus 5 at 10:10–10:13 are
     caught.
6. **Why does the spray rule use a self-join?**
   - Spray means distinct accounts per IP, and PostgreSQL doesn't allow
     `COUNT(DISTINCT)` in a window function.
   - So each failure is joined to the same IP's failures in the hour before
     it, and the distinct accounts are counted.
   - Failures are few, and an index covers `(ip_hash, event_time)`.
7. **How did you find and fix a false positive?**
   - The live data flagged an account whose failures were all
     `user_disabled`: a disabled user still trying, not an attacker.
   - I wrote a failing regression test, excluded `user_disabled` from the
     rules, and kept those attempts visible per user.
   - A mutation run confirms the test catches a regression.
8. **How do you secure the dashboard's database access?**
   - A dedicated `dashboard_reader` role with SELECT on chosen tables only
     and safe columns of quarantine. Nothing on raw data.
   - Its password comes from `.env`, quoted with `sql.Literal` and stored as
     SCRAM.
   - A test runs every panel query as that role and checks the forbidden
     operations fail.
9. **How do you test a dashboard?**
   - Every panel's SQL runs in CI-style integration tests as the read-only
     role, with Grafana macros expanded (and a check that none is left).
   - Static tests check the data source, partition filters, layout and the
     synthetic-data notice.
   - A headless browser screenshot verifies the live render.
10. **What would you improve next?**
    - Alerts on new `suspicious_activity` rows.
    - Windows that cross midnight.
    - Thresholds tuned against labelled traffic.
    - A per-IP failure-rate view.
    - Rebuilding only changed days at larger scale.

## 5 teach-back questions for you (answer in chat)
1. In your own words, why does deleting and re-inserting 3 days every hour
   give the right answer for a late event that arrives 30 hours after it
   happened? What about one 4 days late?
2. Draw the timeline of two overlapping rebuilds if the advisory lock were
   taken *inside* the REPEATABLE READ transaction. Where exactly does the
   error happen, and why?
3. An attacker makes 6 failed logins at 10:08 and 6 at 10:11 on one account.
   Explain why fixed 10-minute buckets miss it and how `RANGE ... PRECEDING`
   catches it.
4. Why is `user_disabled` excluded from the rules but still counted in
   `summary_user_failures_daily`? What would you lose by deleting those rows
   entirely?
5. Someone adds a new table `summary_sessions_daily` and a panel that reads
   it, but forgets the GRANT. Which test fails, with what error, and why
   didn't the unit tests catch it?
