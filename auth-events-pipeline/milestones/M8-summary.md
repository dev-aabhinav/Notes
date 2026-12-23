# M8 summary: measurements

Date: 2026-12-23. All data is synthetic: 60 invented residents, invented
staff, TEST-NET IP addresses.
Raw evidence: `bench/results/2026-12-23-m8-measurements/` in the project
repo. Its `README.txt` lists every command, time, data volume and the
machine. Every number below comes from there.

## What was built and why
**Plain English.**
- The clerk has been copying the guard's logbook every 15 minutes since M5.
- In M8 an **inspector** watches for four hours. The hostel gets busy once
  an hour (a crowd at the gate) and someone tries to break in once an hour.
- The inspector times every sitting and slips wrong lines and late lines
  into the logbook on purpose.
- They pull the clerk's chair away mid-page, then check the clerk's register
  against the guard's **original logbook**, line by line.

The point is that every claim in the README ("no duplicates", "late data is
picked up", "crash-safe") now has a measured run behind it.

```mermaid
flowchart LR
    S[session.sh<br/>4 h: spikes, brute force, spray] --> KC[(Keycloak<br/>event tables)]
    I[inject.py<br/>bad + late events] --> KC
    KC --> P[pipeline<br/>every 15 min]
    P --> W[(warehouse)]
    P --> PR[(pipeline_runs)]
    PR --> RS[run_stats.py<br/>p50 / p95 / max]
    KC --> RC[reconcile.py<br/>key by key, per day]
    W --> RC
    B[backfill.py<br/>scratch DBs:<br/>backfill + crash] --> RC
    W --> DQ[dashboard_queries.py<br/>as dashboard_reader]
```

New files, all in `bench/m8/`:
1. **`common.py`**: settings for the host, SQL inside Keycloak's database
   (`docker compose exec`, since keycloak-db stays unpublished), nearest-rank
   percentile, and a machine line stamped on every output.
2. **`reconcile.py`**: the ground-truth check. Every Keycloak event must be
   in the fact table exactly once or in quarantine. It compares key sets per
   stream and day and exits 1 on any duplicate, missing or extra event.
3. **`session.sh`**: a 4-hour timetable on an absolute clock:
   - each hour, a 10× spike for 10 minutes and a 1-minute brute force;
   - one spray.
   It logs exactly when each scenario ran.
4. **`run_stats.py`**: per-run and per-step statistics from `pipeline_runs`.
   Runs are classed (normal / spike / after_spike) by the session log, never
   by their own counts. It also reports load latency and the quarantine share
   by rule.
5. **`inject.py`**: writes known-bad events (one broken field per case) and
   late events (valid, with old timestamps) into Keycloak's own tables, then
   checks what happened to each.
6. **`backfill.py`**: in scratch databases, a timed backfill, a reconcile and
   a second backfill. Then a crash at each load checkpoint on real events,
   with a check that nothing was kept, and a final load and reconcile.
7. **`dashboard_queries.py`**: times every Grafana panel query as the
   read-only role and counts the partitions each fact-table query reads.

Also:
- `pyproject.toml`: mypy now also checks `bench.m8` (strict), so CI covers
  the bench code.
- RUNBOOK: a "Check the warehouse against Keycloak" section.
- README: a "Measured results" table.
- IDEMPOTENCY_AND_LATE_DATA and DATA_QUALITY: an M8 evidence section each.

## Problems hit
1. **The overlap made the "spike" class wrong.**
   - A spike ends 1–2 seconds after :00, so the next run's interval touched
     it, and its 10-minute overlap re-reads it.
   - Two classes put runs inserting ~800 and ~5,600 rows together.
   - Fix: three classes. "spike" means the interval holds most of the
     spike; "after_spike" means only the overlap reaches it.
2. **The first crash reconcile checked the wrong window.**
   - With no watermark stored, an incremental extract starts at the 24-hour
     initial lookback, not at `--crash-start`.
   - The script now reconciles the window it actually extracted.
3. **The injection check crashed on late events.** `[] and x` returns `[]`,
   which `sum()` can't add to an int. `bool(...)` fixed it; the saved
   outputs come from the fixed version.
4. **A wrong comment about PostgreSQL.** I had written that `jit = off` is
   the server default; it is on. The line was removed, so the dashboard
   timings use the server as configured.
5. **mypy and psycopg rows.** `connect()` returns rows typed
   `tuple[object, ...]`, so arithmetic on them fails strict mypy.
   Annotating the fetched rows as `tuple[Any, ...]` fixed it.
6. **mypy on `bench` picked up an old evidence script**
   (`bench/results/.../fake_sync.py`). Evidence must stay exactly as it ran,
   so mypy checks `bench.m8` only.
7. **The detection rule misfired during spikes. This is a real finding, not
   fixed.** See "Verified results" and "Decisions".
8. **The injected events broke an M1 test.**
   - `test_admin_events_carry_representation_without_passwords` checks
     that Keycloak's admin events always name an actor. It reads the live
     Keycloak, so it saw my 5 `missing_actor` injections.
   - After the measurements I deleted the 50 injected bad events from
     Keycloak (by id; the quarantine rows stay as the record).
   - Then all 91 integration tests passed and the reconcile was still
     clean.
   - Lesson: anything injected into a shared source must be cleaned up when
     the experiment ends.

## Verified results
All on one machine (4 vCPU, 15.7 GiB RAM, Docker Compose), 2026-12-23.

**Long session**, 12:45–16:45 UTC:
- 16 scheduled runs, 16 succeeded on the first try; 31,691 events loaded.
- Rows inserted per run:
  - normal: p50 760, max 836 (n = 8);
  - spike: p50 5,563, max 5,740 (n = 4).
- Events extracted per run, including overlap re-reads: normal p50 1,294;
  spike p50 6,079; after_spike p50 6,181. After a spike, about 5,300 rows
  come back unchanged.
- Seconds per run (pipeline work): normal p50 1.366, max 1.490; spike p50
  2.604, max 3.257.
- Per step, all 16 runs (p50 / p95): extract 0.165 / 0.791, user lookup
  0.021 / 0.033, transform 0.190 / 0.438, load 0.098 / 0.274.
- Load latency, event to warehouse: p50 5.9 min, p95 13.3 min, max 17.1
  (the injected late events).

**Quarantine:**
- 50 known-bad events were injected through Keycloak: 10 cases × 5, one of
  them breaking two rules at once.
- All 50 were quarantined with exactly the expected rule ids, 0 were loaded,
  and the run recorded `rows_quarantined = 50`.
- Organic traffic: 0 quarantined. Share over the session: 50 of 31,741
  (0.158%), all injected.

**Re-runs:**
- The same hour run twice on the live warehouse: 6,184 extracted, 0
  inserted, 6,184 unchanged, both times.
- 18,795 rows = 18,795 distinct keys.

**Crash:**
- A child process loading 6,586 real events was killed with `os._exit(9)`
  at each checkpoint: after partitions, after staging, after the upsert
  (before the watermark update), and after the watermark update (before
  commit).
- Each time nothing was kept: 0 rows, no watermark, no staging table.
- The next load inserted 6,586 and the one after changed nothing; the
  reconcile was clean.
- Repeated 3 times. 38 integration tests also passed.

**Late data** (written into Keycloak after the watermark, 13:00, had passed):
- 12:58: picked up by the 13:15 run's overlap.
- 12:37, Dec 21 09:20 and Dec 19 22:20: missed, as designed.
  - The reconcile showed 20 missing.
  - A backfill of each window inserted exactly 5. The watermark stayed at
    13:15.
  - Then the reconcile showed 0 missing.
- Summaries:
  - Dec 21 09:00 went from 452 to 457 at the next hourly rebuild (inside
    the 3-day lookback).
  - Dec 19 22:00 stayed at 51 until a manual `summaries --day 2026-12-19
    --days 1`, which made it 56.

**Backfill** into an empty database:
- 11,805 events over 5 UTC days took 2.31–2.56 s over 3 runs (4,604–5,108
  events/s).
- The reconcile was clean, and a second backfill inserted 0.

**After the session:**
- Keycloak 44,172 = 44,122 loaded + 50 quarantined.
- 0 duplicates, 0 missing, 0 extra.

**Dashboard:**
- All 12 panel queries ran as `dashboard_reader`; the slowest p95 was
  13.8 ms.
- The fact-table panels read 2 of 5 day partitions.

**Detection:**
- Flagged: all 4 brute-force runs against enabled accounts (peaks 40–45)
  and the spray (12 accounts from one IP).
- The run that hit a disabled account (42 `user_disabled` failures) was not
  flagged, by design.
- **24 false brute-force findings** (peaks 10–17), every one peaking in a
  spike.
  - Cause: spike mode replays the normal mix 10× faster over the same 60
    residents, so each makes about 33 visits in 10 minutes. Ordinary typos
    then reach the threshold of 10.
  - No false finding peaked outside a spike.

**Not measured yet:** real BigQuery (not connected), so BigQuery duplicates
and timings.

## Decisions and trade-offs
- **Ground truth = Keycloak's tables, not the pipeline's counters.** A bug
  in the pipeline could fool its own counters; it can't change what Keycloak
  stored. The cost is reading Keycloak's database directly, which works only
  in this local setup and only for the 7 days Keycloak keeps.
- **Inject into Keycloak, not into `raw_events`.** It tests the real API
  path end to end. The cost: some rules can't be reached that way (realm
  filter, primary key, API window). The file lists them; unit tests cover
  them.
- **Don't invent enum values.** A made-up event type could break Keycloak's
  own API. The bench uses a real but unused type instead.
- **Scratch databases for destructive tests.** The backfill and crash tests
  never touch the live warehouse. The live one gets only the read-only
  reconcile and the "same window twice" test, which writes nothing new by
  design.
- **Small n stated honestly.** With 4–16 runs, p95 equals the max. The
  outputs print `n` and the README says "4-hour session". A bigger sample
  would need a longer session, not a cleverer statistic.
- **The detection false positives are reported, not tuned away.**
  Lowering their count by raising the threshold until the measurement looks
  good would be fitting the rule to the bench. Two honest fixes:
  1. make spike mode add *people* rather than speed (closer to a real rush
     at the gate);
  2. change the rule, for example require failures from more than one IP,
     or compare with the account's own usual failure rate.
  This is a design decision for M9.

## How to run
With the stack up (`docker compose up -d`), from the project repo:

```bash
PYTHONPATH=. .venv/bin/python -m bench.m8.reconcile
```

```bash
setsid nohup bench/m8/session.sh 2026-12-24T09:00:00Z 4 bench/results/<date>-m8/session_log.tsv &
```

```bash
PYTHONPATH=. .venv/bin/python -m bench.m8.run_stats --from <start> --to <end> --session-log bench/results/<date>-m8/session_log.tsv
```

```bash
PYTHONPATH=. .venv/bin/python -m bench.m8.inject bad --per-case 5 --out bench/results/<date>-m8/injected_bad.json
```

```bash
PYTHONPATH=. .venv/bin/python -m bench.m8.inject late --label a --at 2026-12-24T09:58:00+00:00 --out bench/results/<date>-m8/late_a.json
```

```bash
PYTHONPATH=. .venv/bin/python -m bench.m8.inject check bench/results/<date>-m8/injected_bad.json bench/results/<date>-m8/late_a.json
```

```bash
PYTHONPATH=. .venv/bin/python -m bench.m8.backfill --start <day> --end <time> --crash-start <time> --crash-end <time>
```

```bash
PYTHONPATH=. .venv/bin/python -m bench.m8.dashboard_queries --repeat 20
```

Late events must be injected **after** the watermark has passed their time
(check `pipeline_state`), and not in the first minute after a quarter hour,
when a run may be reading.

## 10 interview Q&As
1. **How do you know you have no duplicates?**
   - The fact table has a primary key on the event key.
   - Beyond that, a reconcile against Keycloak's own tables, per day: after
     a 4-hour session, 44,172 Keycloak events = 44,122 loaded + 50
     quarantined, with 0 duplicates, 0 missing and 0 extra.
2. **What happens if the process dies after writing rows but before moving
   the watermark?**
   - Both are in one transaction, so PostgreSQL rolls both back.
   - Measured: killed with `os._exit(9)` right after the upsert on 6,586
     real events, it kept 0 rows. The rerun loaded all 6,586 once.
3. **Why `os._exit` and not raising an exception?** An exception runs
   Python's cleanup (`with`, `finally`), which could hide a bug by rolling
   back politely. `os._exit` is closer to a power cut: only the database's
   own guarantees are left.
4. **What are your throughput numbers?**
   - Per 15-minute run: about 760 new rows normally and 5,600 in a 10×
     spike, in 1.4 s and 2.6 s (p50) of pipeline work.
   - A backfill of 11,805 events took about 2.5 s.
   - This is small synthetic data on one machine, and I'd say so. The point
     is correctness under failure, not scale.
5. **What's your end-to-end latency?** p50 5.9 min, p95 13.3 min. It is
   mostly the 15-minute schedule plus the wait for the interval to close;
   processing takes seconds.
6. **How late can an event be and still be picked up?**
   - Up to the 10-minute overlap automatically.
   - Later than that, a backfill of the window. Shown with events 23
     minutes to 3½ days behind the watermark: each backfill inserted
     exactly the missing 5.
7. **How do summaries handle late data?**
   - They rebuild the last 3 days every hour, so a late event in that range
     shows up within the hour (452 → 457).
   - Older days need a manual rebuild (51 → 56), which the RUNBOOK
     documents.
8. **How did you prove your validation works on real traffic?**
   - I wrote 50 broken events into Keycloak's own tables, each a copy of a
     real event with one field broken.
   - All 50 were quarantined with exactly the expected rules; none was
     loaded.
9. **What did measuring teach you that tests didn't?**
   - The brute-force rule flags ordinary users under the simulator's spike
     (24 false findings), because spikes make the same 60 people log in 10×
     faster.
   - Unit tests with hand-made rows couldn't show that. I reported it rather
     than tuning the threshold to the bench.
10. **Why is your p95 equal to your max?** Nearest-rank p95 of 16 values is
    the 16th. I print `n` with every percentile so nobody reads more
    precision into it.

## 5 teach-back questions (answer in your own words)
1. Why does the reconcile compare **sets of keys** per day instead of
   counting rows, and what mistake would counting miss?
2. The run right after a spike extracts as many events as the spike run but
   inserts about 800. Where do the other ~5,300 go, and why is that correct?
3. Walk through what PostgreSQL does when the loader is killed after the
   upsert but before the watermark update. Why is nothing kept?
4. Why was the 12:58 event loaded automatically but the 12:37 one not?
   Which setting decides it, and what does raising it cost?
5. Why are the 24 false brute-force findings a property of the *simulator's
   spike* as much as of the rule? Propose a fix for each side.
