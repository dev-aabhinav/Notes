# M9 summary: the spike fix, system design, final docs and demo

Date: 2026-12-23/24 (UTC). All data is synthetic.
Raw evidence: `bench/results/2026-12-23-m9-spike-crowd/` in the project
repo. Every number below comes from there or from M8's results.

## What was built and why
**Plain English.**
- M8's inspector noticed the warden's red list filled up every time the gate
  got busy: 24 ordinary residents were listed as burglars.
- The cause was in how we *staged* busy hours. We made the same 60 residents
  walk through the gate 33 times each in 10 minutes, so their usual fumbling
  with keys added up to a break-in pattern.
- A real busy hour is the whole campus arriving. M9 stages it that way (600
  people, each coming as often as usual). It leaves the red-list rule alone,
  re-runs the same 4-hour inspection, and finishes the paperwork.

```mermaid
flowchart LR
    M8[M8: 24 false findings<br/>all during spikes] --> C{cause?}
    C -->|peaks only in spikes| SIM[simulator: same 60 people,<br/>33 visits each in 10 min]
    SIM --> FIX[spike = crowd of 600,<br/>normal rate per person]
    FIX --> T[regression test<br/>20 seeds: old ≥ 10, new < 10]
    FIX --> RE[same 4 h session,<br/>same seeds]
    RE --> R[0 false findings,<br/>4 of 5 attacks flagged]
```

1. **The spike fix** (`simulator/scenarios.py`, `simulator/__main__.py`):
   - `spike_crowd()` returns 600 people, the first 60 being the regulars;
     `plan_spike()` draws from it.
   - `seed` creates all 600 in Keycloak.
   - Normal traffic and the attacks are unchanged.
2. **Tests**: four new ones, including the regression test that reproduces
   M8's problem and proves the fix. The wiring test was mutation-checked.
3. **`bench/m8/detections.py`**: scores any time range's detections against
   the session log. On the M8 session it reproduces the hand analysis
   exactly.
4. **The re-measure**: the same driver, seeds and 4 hours as M8,
   20:00–24:00 UTC.
5. **Docs**:
   - `docs/SYSTEM_DESIGN.md`: requirements, design table, correctness table
     with evidence, measured performance, failure modes, scaling directions
     without invented numbers, and trade-offs.
   - ADR 0028.
   - README: final status, M9 results, the demo GIF with an honest caption.
   - ARCHITECTURE status, RUNBOOK seeding note, bench README.
6. **Demo GIF** (`docs/demo.gif`, 3.5 MB, about 36 s): Grafana dashboard
   scrolling, then Airflow's incremental DAG and its runs. It was recorded
   with Playwright's video capture, trimmed past the login pages, and
   converted with ffmpeg (palette, 5 fps, 900 px wide).
7. **Notes**:
   - the final interview story, with 30-second, 2-minute and 10-minute
     versions, the demo script and 70 questions;
   - resume bullets from measured numbers only;
   - walkthroughs and glossary.

## Problems hit
1. **The Docker daemon stopped while idle again.** No traffic was produced
   between 17:03:37 and 19:46:00 UTC on Dec 23. I restarted it. The
   reconcile shows nothing missing (no events were lost, only not
   produced), and the gap is visible and explained in the GIF caption.
2. **Two seeders at once.** Restarting the always-on simulator (which seeds
   at startup) while running `seed` by hand split the 540 new users 282 and
   258. That's safe, because an existing user returns HTTP 409, which
   `create_user` treats as "already there". A query against Keycloak's
   `user_entity` confirmed all 600 exist.
3. **A test that couldn't fail.** The first wiring test passed even with the
   bug put back. The simulator's typo usernames (`<name>x`) looked like
   "people beyond the regulars". Mapping them back with
   `removesuffix("x")` made the mutation fail the test. Lesson: run the
   mutation, don't assume the test catches it.
4. **Airflow's UI loads in two steps.** The first recording caught raw
   translation keys and placeholder rows. The recorder now waits for real
   text and clicks the Runs tab instead of reloading.
5. **Notes repo authorship.** Two of the final checks failed on the Notes
   repo:
   - GitHub lists `claude` as a contributor;
   - 4 commits are authored by Claude.
   Cause: the repo's **default branch is `claude/huddle-mern-project-a4v3pf`**,
   from an earlier, unrelated project (Huddle notes, October–November), and
   GitHub counts contributors on the default branch. `main`, where all this
   project's work is, has only your commits. Changing the default branch is
   a repository setting that affects other projects in that repo, so it was
   left for you to decide.

## Verified results
| | M8 session (old spike) | M9 session (crowd spike) |
|---|---|---|
| False brute-force findings | 24, all peaking in a spike | **0** |
| Attacks flagged | 4 of 5 | 4 of 5 |
| Rows inserted per spike run (p50) | 5,563 | 5,644 |
| Seconds per spike run (p50) | 2.604 | 2.685 |
| Seconds per normal run (p50) | 1.366 | 1.400 |
| Load latency p50 / p95 | 5.9 / 13.3 min | 5.8 / 13.1 min |
| Reconcile after the session | 44,172 = 44,122 loaded + 50 quarantined | 78,254 = 78,254 loaded |
| Duplicates / missing | 0 / 0 | 0 / 0 |

- The miss in both sessions: a brute force against an account the
  simulator had disabled (`user_disabled`), excluded by the rule on purpose
  since M7.
- Regression test, 20 seeds, the worst person's failures in a 10-minute
  spike: old shape 11–19, new shape 5–8. The threshold is 10.
- All tests passed: 240 unit, 91 integration. CI green.
- Not measured: real BigQuery (not connected).

## Decisions and trade-offs
- **Fix the input, not the detector.** Raising the threshold would have
  made the M8 numbers look good and weakened detection of slower guessing.
  The evidence (every false peak inside a spike) pointed at the traffic
  model.
- **The crowd is a superset of the regulars.** This keeps normal traffic
  and all earlier measurements comparable. Only the spike changes.
- **Same seeds and same driver for the re-measure**, so the difference is
  the change, not a different random day.
- **Scaling section without numbers.** The honesty rule forbids estimates.
  The design directions (push instead of poll, BigQuery primary, streaming
  windows) are described in words and labelled "not measured".
- **The GIF shows the real data**, including M8's old false findings still
  inside the 3-day window, and the caption explains them. It was not
  re-recorded to look cleaner.
- **No VM deployment.** It was optional and needs your approval, because a
  VM costs money.

## How to run
```bash
docker compose up -d --build simulator && docker compose run --rm simulator seed
```

```bash
setsid nohup bench/m8/session.sh <START_ON_A_QUARTER_HOUR> 4 bench/results/<date>-session/session_log.tsv &
```

```bash
PYTHONPATH=. .venv/bin/python -m bench.m8.detections --from <start> --to <end> --session-log bench/results/<date>-session/session_log.tsv
```

```bash
PYTHONPATH=. .venv/bin/python -m bench.m8.run_stats --from <start> --to <end> --session-log bench/results/<date>-session/session_log.tsv
```

```bash
PYTHONPATH=. .venv/bin/python -m bench.m8.reconcile
```

```bash
.venv/bin/python -m pytest -q -p no:cacheprovider tests/unit/test_simulator.py
```

## 10 interview Q&As
1. **What did measuring find that tests didn't?** A 10× spike produced 24
   false brute-force alerts. Unit tests used hand-made rows and couldn't
   show it.
2. **How did you decide it was the simulator, not the rule?** Every false
   finding peaked inside a spike and none outside. The simulator made the
   same 60 people visit 33 times in 10 minutes; normal typos then summed to
   10 failures.
3. **Why not raise the threshold?** It would hide the symptom and weaken
   detection of slower guessing. The input was wrong, so I fixed the input.
4. **How do you prove a fix?**
   - A regression test that shows the old behaviour fails and the new one
     passes, over 20 seeds.
   - The same experiment re-run: 0 false alerts instead of 24, the same
     attacks flagged.
5. **How do you know your measuring tool is right?** It reproduces an
   earlier independent analysis exactly: 24 false findings on the M8
   session.
6. **Why is the crowd's first 60 the regulars?** So normal traffic and all
   earlier numbers stay comparable; only the spike changes. The generator
   draws people in a fixed order, so a longer list starts with the shorter
   one.
7. **One attack wasn't flagged. Is that a miss?** It hit a disabled account
   (`user_disabled`), which can't be broken into. Excluding those failures
   was itself a fix for a false positive in M7.
8. **What's in your system design doc that isn't in the architecture
   doc?** Requirements, a correctness table mapping each risk to its
   mechanism and its measured evidence, failure modes with recovery, and
   scaling directions, stated without invented numbers.
9. **How would you scale it?** Push instead of poll (an event-listener SPI
   to a queue), BigQuery as the primary store, chunked or distributed
   transforms, and streaming windows for detection. The idempotent load
   stays the same.
10. **What would you do with real traffic?** Tune the thresholds against a
    known-good baseline, probably per account, and evaluate windows across
    midnight.

## 5 teach-back questions (answer in your own words)
1. Explain, with the numbers, why 60 people at 10× speed produce false
   brute-force alerts but 600 people at normal speed don't.
2. Why does `make_residents(600, seed)[:60] == make_residents(60, seed)`
   hold? What change to `make_residents` would break it?
3. The regression test asserts that the *old* shape fails. Why is that
   assertion as important as the one about the new shape?
4. `detections.py` takes attack targets from the session log, not from the
   findings. What would go wrong if it used the findings?
5. Pick one row of SYSTEM_DESIGN's correctness table and explain the
   mechanism and its evidence without looking.
