# M11 summary: final documentation and interview preparation

## What was done
- **miniDB repository:**
  - `docs/SYSTEM_DESIGN.md`: goals and requirements with the evidence for each, the architecture, key flows, measured
    capacity and built-in limits, a failure-mode table, security, and what would change at 10-100x.
  - README: a status line, highlights, a documentation index, the milestone history folded away.
  - ARCHITECTURE: stale "not yet" notes from early milestones removed.
  - A documentation audit (stale statements, every relative link and anchor in both repositories: 0 broken).
- **Notes:** `INTERVIEW_PREP.md` (three pitches, the whiteboard, the numbers with their files, eight stories, topic
  sheets pointing to each milestone's questions, honest answers to curveballs), this summary, the README index.

## The complete document set
| miniDB (public) | Notes (private) |
|---|---|
| README, `docs/SYSTEM_DESIGN.md`, `docs/ARCHITECTURE.md`, 38 ADRs, `docs/API.md`, `docs/BENCHMARKS.md`, `docs/DEPLOYMENT.md`, `docs/RUNBOOK.md`, `bench/results/` | `INTERVIEW_PREP.md`, `GLOSSARY.md`, `CPP_FEATURES.md`, `WEB_FEATURES.md`, a walkthrough for every code, build and script file, M0-M11 summaries |

## Verified at the end of the project
| Check | Result |
|---|---|
| CI on the last code commit: Release, ASan+UBSan, TSan, web dashboard | green; deploy workflow green (image built, smoke-tested, pushed) |
| Full test suite (M9, last engine change) | 262 / 262 in each of Release, ASan+UBSan, TSan |
| Crash campaign after the last durability change (M9) | all passed (2 x 1,000 tree kills, 4 x 300 bank / table, 200 crash-lab runs) |
| Links in all Markdown files of both repositories | 0 broken |
| Mermaid diagrams | all parse |

## Still open (your decisions)
1. **Go live:** create the Oracle Cloud and Vercel accounts and follow `docs/DEPLOYMENT.md` (about 30 minutes).
2. **Teach-back answers** for M0-M11 (none given yet).
3. **Notes history:** whether to rewrite it to remove commit `5941361` (needs a force-push).
4. Optional engine work, deferred by your choices: scalable buffer pool, group commit, smaller log records.

## 10 interview questions (with model answers)

**1. Give me the 30-second version of your project.** See `INTERVIEW_PREP.md`, section 1: a relational database from
scratch in C++17 with WAL and ARIES-style recovery, B+ trees, strict 2PL, a SQL planner, an HTTP API and a live dashboard;
durability tested with thousands of randomized kills; every number from a saved run.

**2. Walk me through what happens when I commit.** Each page change was already logged as a byte-range record with the
page's LSN updated; each finished operation has an OP_END for logical undo. Commit appends COMMIT, fsyncs the log up to it
(the commit point), then releases locks. Data pages are written later by the buffer pool, after the log up to their LSN.

**3. What are the failure modes of your system and how is each handled?** Process crash and power loss (recovery, tested),
crash during recovery (CLRs), deadlocks (detector), runaway queries (deadline), abuse (limits), bad releases (smoke test
and rollback), VM loss (scripted rebuild). Untested: disk full. (`docs/SYSTEM_DESIGN.md`, section 6.)

**4. What would break first at 10x the load?** The single buffer pool mutex (two threads already slower than one), then
one fsync per write commit, then log volume. The fixes are a partitioned pool, group commit and smaller log records.

**5. How did you keep your documentation honest?** Every number links to a results file with the date, command, machine
and raw output; superseded results are marked; there is a "not measured" list; a link checker and a diagram parser run
over the documents; claims I could not verify are worded as such.

**6. What is the most important thing you learned?** That passing tests are evidence about the runs, not proof: two
recovery bugs survived 1,000 passing runs, and one test was tolerating an impossible state. Make tests refuse impossible
states, and re-run stress tests whenever timing changes.

**7. How do you decide what not to build?** By measurement and by the goal: features were scoped by the owner at each
milestone with the trade-offs laid out (for example, read-only transactions and truncation in M9; the scalable pool
deferred), and every deferral is recorded with its measured cost.

**8. How would you add replication?** Ship the log: a standby applies the primary's records with the same redo code;
failover promotes it after replaying to the last durable LSN. The base-LSN log format already supports reading from a
position; segment-based retention would be needed so the primary keeps what standbys have not received.

**9. Why one process for the API and the engine?** The dashboard needs internal state (tree nodes, frames, the log tail)
that only the engine has; in-process, handlers read it under the right latches. The cost is shared fate, mitigated by the
crash lab using a separate worker.

**10. What would you change if you started again?** A base LSN in the log format from day one, impossible-state checks in
the crash harness from day one, and side-by-side measurements before trusting any constant.

## 5 teach-back questions for you
1. Give the 2-minute pitch out loud, then draw the whiteboard from memory and check it against `INTERVIEW_PREP.md`.
2. Pick any row of the failure-mode table in `docs/SYSTEM_DESIGN.md` and explain the mechanism down to the function names.
3. Tell story 1 (the undo-order bug) in two minutes, including how you made it reproducible.
4. Explain to a non-engineer why reads became six times faster in M9.
5. Name three things miniDB does not do that a production database must, and how you would add the first.
