# M0 summary: repo setup and decisions

Date: 2026-12-19. Project repo: `dev-aabhinav/auth-events-pipeline`.

## What was built and why
- **Local repo with your git identity** (`Abhinav Tiwari
  <abhinav.tiwari.civ22@itbhu.ac.in>`, the email on all your previous Notes
  commits) set in both repos, plus `commit.gpgsign=false` locally because the
  build environment's default signing key is not yours.
- **Layout** (ADR 0001): `dags/`, `pipeline/`, `simulator/`, `sql/`,
  `tests/{unit,integration}/`, `bench/results/`, `deploy/`, `docs/adr/`.
  Logic goes in `pipeline/` (no Airflow imports); DAGs stay thin.
- **`pipeline/config.py`**: the one place that reads environment variables;
  frozen `Settings`; secrets required with no defaults, all missing ones named
  in one error, hidden from `repr`; integer validation; `bigquery_enabled`
  switch. Why now: every later milestone needs settings, and secret handling is
  easiest to get right before anything uses it.
- **`.gitignore`** (secrets first: `.env`, `secrets/`, key-file patterns),
  **`.env.example`** (every variable, `CHANGE_ME` for secrets), **MIT LICENSE**.
- **CI**: GitHub Actions running ruff lint, ruff format check, strict mypy and
  pytest on Python 3.12, with read-only permissions and pinned tool versions.
- **Docs**: 14 ADRs, first `ARCHITECTURE.md` (component diagram, both DAGs,
  sequence diagrams for a normal run, a crash between load and watermark, a
  late event and a backfill, draft ER model), README with honest status. All 9
  Mermaid diagrams were rendered with mermaid-cli to check they parse.

```mermaid
flowchart LR
    subgraph repo[auth-events-pipeline]
        CFG[pipeline/config.py<br/>Settings from env] --> T[tests/unit/test_config.py<br/>10 tests]
        DOCS[docs/: 14 ADRs + ARCHITECTURE]
        SK[dags/ sql/ simulator/ deploy/ bench/<br/>empty, filled from M1]
    end
    repo --> CI[GitHub Actions:<br/>ruff, mypy strict, pytest]
```

## Things found while setting up (good interview stories)
0. **The build environment can't create repositories**, so you created
   `dev-aabhinav/auth-events-pipeline` (public) with a title-only README. The
   local M0 history was **merged** with GitHub's initial commit (not rebased), so
   no commit's date changed; the project README replaced the title-only one.
1. **Airflow 2 is end of life.** The brief said "Airflow 2.x"; Airflow's own
   support table says 2.x reached EOL on 2026-04-22 (last release 2.11.2), current
   is 3.4.1. ADR 0003 picks 3.4.1. You can overrule this before M5.
2. **Picking PostgreSQL 18 from evidence, not habit.** Keycloak 26.8's build
   pins PostgreSQL 18 as its tested database, and Airflow 3.4.1 lists 14-18 as
   supported. One version everywhere.
3. **Keycloak writes events with asynchronous commit** (its database guide
   says so). A durability nuance worth knowing when reasoning about late data.
4. **BigQuery sandbox may not allow MERGE.** My understanding is that the
   sandbox blocks DML statements and expires tables after 60 days. ADR 0008
   records this as *to verify in M6*, with a no-DML fallback (rewrite whole date
   partitions). I'll ask before anything that could cost money.
5. **Mermaid treats `;` as a line break in sequence diagrams.** Caught by
   rendering the diagrams before committing.

## Verified results (run in this milestone)
| Check | Result |
|---|---|
| `ruff check .` | All checks passed |
| `ruff format --check .` | 8 files already formatted |
| `mypy` (strict) | no issues in 3 source files |
| `pytest` | 10 passed |
| Mermaid diagrams (README + ARCHITECTURE) | 9/9 render |
| Authorship check (`git log --format='%an <%ae>%n%b'`) | only Abhinav Tiwari, no trailers |
| GitHub Actions on `021c517` (run 50542852180) | success |

No performance numbers exist yet.

## Key decisions and trade-offs (details in the ADRs)
| Decision | Trade-off accepted |
|---|---|
| Airflow 3.4.1, LocalExecutor, TaskFlow | Fewer tutorials than 2.x; single machine |
| Python 3.12 | None significant; matches the Airflow image |
| Pandas | In-memory per window; fine for thousands of rows |
| Custom validation rule table | I maintain the rule code myself |
| PostgreSQL 18, daily partitions | Must create partitions ahead of loads |
| BigQuery optional, MERGE | Sandbox limits may require billing or a fallback |
| SQL summaries in Airflow (no dbt) | I hand-write delete+insert; no lineage UI |
| Grafana, provisioned | Less "business friendly" than Metabase |
| Recorded fixtures + injected clock | Fixtures must be re-recorded if the API changes |
| Local Compose + recording | Reviewers need Docker or the GIF |
| Env vars + Airflow connections | No secrets manager; fine for a demo |

Deferred to the milestone where they can be verified: events API behaviour
(M1), event key (M2), raw landing (M2), IP privacy (M3), `DO NOTHING` vs
`DO UPDATE` (M4).

## How to run it and its tests
```bash
cd auth-events-pipeline
python3 -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]"
ruff check . && ruff format --check . && mypy && pytest
```

## 10 interview questions with model answers
1. **What problem does this project solve?** Turning a stream of security
   events from an identity server into trustworthy tables: correct under
   re-runs, crashes and late data, with bad rows quarantined, not silently
   dropped or loaded.
2. **What is an ADR and why write them?** A one-page record of a decision: the
   context, the choice, the rejected alternatives and the consequences. It
   stops the same debate from repeating, and helps a new team member understand
   *why*, not just *what*.
3. **Why did you choose Airflow 3 over 2?** Airflow 2 is end of life since April
   2026, so no more security fixes. The concepts I rely on (data intervals,
   retries, backfills) are the same in 3.
4. **Why is the business logic outside the DAG files?** DAG files are imported
   by the scheduler repeatedly; heavy imports slow it down. Logic outside Airflow
   is unit-testable in milliseconds and reusable from CLIs.
5. **How do you handle secrets?** Environment variables read by one module;
   `.env` git-ignored; no defaults for secrets so a missing one fails at startup;
   `repr=False` so they never reach logs; a least-privilege service account
   instead of the admin user.
6. **Why fail fast on missing configuration?** A run that discovers a missing
   password after extracting data leaves partial work and confusing errors.
   Failing at startup costs nothing and names the exact problem.
7. **Why PostgreSQL for the local warehouse?** Real transactions let the load
   and watermark commit atomically; declarative partitioning; Grafana and
   Airflow both speak to it.
8. **Why is BigQuery optional?** The whole stack must run free with no cloud
   account. Loading is enabled only when both a project and a key are set.
9. **What does your CI check and why pin tool versions?** Lint, formatting,
   strict typing and unit tests on every push. Pins make results reproducible: a
   new linter release can't break CI on code nobody changed.
10. **Why test configuration code at all?** It guards security properties
    (secrets not in logs, empty hash keys rejected) and prevents silent
    misconfiguration such as a page size of 0 making paging loop forever.

## 5 teach-back questions for you (answer in chat)
1. In your own words, using the hostel analogy, what is the watermark and why
   do we also need an overlap window?
2. Why must `pipeline/` never import Airflow? Give two concrete consequences of
   breaking that rule.
3. `Settings` uses `frozen=True` and `field(repr=False)`. What does each one
   prevent, and what is a realistic bad outcome of removing each?
4. Why does the PostgreSQL fact table's primary key have to include
   `event_date`, and what does that imply about how `event_date` is computed?
5. The brief said Airflow 2.x and you're using 3.4.1. An interviewer asks "isn't
   that just chasing the newest version?" How do you answer?
