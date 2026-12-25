# auth-events-pipeline learning notes

Notes for https://github.com/dev-aabhinav/auth-events-pipeline. These are for
me only: never copy them into the public project repo.

> Warning: as of 2026-12-19 this Notes repository is **public** on GitHub
> (checked with the GitHub API). Make it private (Settings → General → Danger
> Zone → Change visibility) if these notes should stay private.

## Reading order
1. `GLOSSARY.md`: read the analogy at the top, skim the rest; come back
   whenever a word is unclear.
2. `milestones/M0-summary.md`: setup and every stack decision.
3. In the project repo: `docs/adr/README.md` and the 14 ADRs, then
   `docs/ARCHITECTURE.md`.
4. `walkthrough/` (mirrors the project repo's paths). M0 order:
   1. `pyproject.toml.md` (packaging, pytest/ruff/mypy settings)
   2. `pipeline/__init__.py.md` (packages; also covers `simulator/__init__.py`)
   3. `pipeline/config.py.md` (first Python concepts: dataclasses, properties,
      dependency injection, exceptions)
   4. `tests/unit/test_config.py.md` (pytest concepts)
   5. `.gitignore.md`, `.env.example.md` (secrets)
   6. `.github/workflows/ci.yml.md` (CI)
5. `milestones/M1-summary.md`, then the M1 walkthroughs in this order:
   1. `docker-compose.yml.md` (Docker and Compose concepts)
   2. `deploy/keycloak/demo-realm.json.md` (Keycloak concepts: realms, clients,
      grants, roles, event settings)
   3. `deploy/simulator/Dockerfile.md` (also covers `.dockerignore`)
   4. `simulator/identity.py.md`, `simulator/scenarios.py.md` (planning)
   5. `simulator/keycloak.py.md` (HTTP, tokens), `simulator/runner.py.md`
      (threads, Protocol), `simulator/__main__.py.md` (CLI)
   6. `tests/unit/test_simulator.py.md`
   7. `tests/integration/test_keycloak_events_api.py.md` (with the project's
      ADR 0015 open next to it)
   8. `bench/keycloak_api_survey.py.md`
   `.env.example.md` was updated for the simulator variables.
6. `milestones/M2-summary.md`, then the M2 walkthroughs in this order:
   1. `sql/001_state_and_raw_landing.sql.md` (SQL types, constraints, indexes)
   2. `pipeline/db.py.md` (connections, transactions, migrations, advisory lock)
   3. `pipeline/keycloak_client.py.md` (timeouts, retries, backoff, tokens)
   4. `pipeline/window.py.md` (the window rule; read ADR 0018 alongside)
   5. `pipeline/extract.py.md` (paging by time, tie requests; also covers
      `streams.py` and `keys.py`)
   6. `pipeline/state.py.md` (forward-only watermark, upsert)
   7. `pipeline/raw_landing.py.md` (raw landing, idempotent rerun)
   8. `pipeline/run_extract.py.md` (also covers `pipeline/__main__.py`)
   9. `tests/unit/fakes.py.md` (fixtures, FakeKeycloak, the M2 unit tests)
   10. `tests/integration/test_extract_pipeline.py.md`
7. `milestones/M3-summary.md`, then the M3 walkthroughs in this order:
   1. `pipeline/privacy.py.md` (hashing, HMAC, pseudonymisation)
   2. `pipeline/transform.py.md` (pandas concepts: DataFrame, dtypes, NA, map)
   3. `pipeline/validate.py.md` (boolean masks, rule table; open the project's
      `docs/DATA_QUALITY.md` alongside)
   4. `pipeline/run_transform.py.md` (also covers `quarantine.py`,
      `sql/002_quarantine.sql`, the `transform` CLI and the integration tests)
   5. `tests/unit/test_validate.py.md` (the M3 unit-test techniques)
   Then the project's ADRs 0020 and 0021.
8. `milestones/M4-summary.md`, then the M4 walkthroughs:
   1. `pipeline/db.py.md`, **M4 section** (the autocommit bug: read this first)
   2. `pipeline/load.py.md` (partitioning, staging, COPY, upsert, MVCC; also
      covers `partitions.py` and `sql/003_fact_and_runs.sql`)
   3. `pipeline/run_pipeline.py.md` (run tracking, the `run`/`load` CLI, the
      real runs)
   4. `tests/integration/test_load.py.md` (crash tests, killed process,
      mutation check)
   Then the project's ADRs 0022 and 0023 and `docs/IDEMPOTENCY_AND_LATE_DATA.md`.
   Corrections were added to `pipeline/run_extract.py.md` and
   `pipeline/state.py.md`.
9. `milestones/M5-summary.md`, then the M5 walkthroughs:
   1. `pipeline/state.py.md`, **M5 section** (the watermark gap bug: read first)
   2. `pipeline/orchestration.py.md` (data intervals, timetables, pendulum,
      XCom: the Airflow task bodies without Airflow)
   3. `dags/auth_events_incremental.py.md` (DAG, TaskFlow, retries, catchup;
      also covers `dags/_shared.py` and `.airflowignore`)
   4. `pipeline/alerts.py.md` (callbacks, webhooks)
   5. `pipeline/maintenance.py.md`, then `dags/auth_events_maintenance.py.md`
   6. `deploy/airflow/Dockerfile.md` (constraints, `--no-deps`, `pip check`)
   7. `docker-compose.yml.md`, **M5 section** (the Airflow services)
   8. `tests/integration/test_orchestration_steps.py.md`,
      `tests/dags/test_dag_integrity.py.md`
   Also updated: `pipeline/run_pipeline.py.md` (resume_run),
   `.github/workflows/ci.yml.md` (the `dags` job), `.env.example.md`.
   Then the project's ADRs 0024 and 0025 and `docs/RUNBOOK.md`.
10. `milestones/M6-summary.md`, then the M6 walkthroughs:
    1. `pipeline/bigquery_sync.py.md` (BigQuery, partitions, WRITE_TRUNCATE,
       fingerprints, snapshots: the core of M6)
    2. `sql/004_bigquery_sync_state.sql.md`, `sql/bigquery/daily_counts.sql.md`
    3. `dags/auth_events_incremental.py.md`, **M6 section** (the skipped task)
    4. `pipeline/__main__.py.md` (the whole CLI, including `bigquery-sync`
       and `bigquery-check`)
    5. `tests/unit/test_bigquery_sync.py.md`,
       `tests/integration/test_bigquery_sync.py.md`
    Also updated, in M6 sections: `pipeline/config.py.md`,
    `docker-compose.yml.md`, `.env.example.md`, `tests/unit/fakes.py.md`,
    `tests/dags/test_dag_integrity.py.md`, `pyproject.toml.md`.
    Then the project's ADR 0026 and the RUNBOOK's "BigQuery" section.
11. `milestones/M7-summary.md`, then the M7 walkthroughs:
    - `walkthrough/sql/005_summaries.sql.md` (tables, the read-only role)
    - `walkthrough/sql/summaries/summary_logins_hourly.sql.md` (shared SQL concepts first)
    - `walkthrough/sql/summaries/summary_user_failures_daily.sql.md`
    - `walkthrough/sql/summaries/summary_admin_actions_daily.sql.md`
    - `walkthrough/sql/summaries/suspicious_activity.sql.md` (the two rules)
    - `walkthrough/pipeline/summaries.py.md` (the rebuild)
    - `walkthrough/dags/auth_events_daily_summary.py.md`
    - `walkthrough/deploy/grafana/provisioning/datasources/warehouse.yaml.md`
    - `walkthrough/deploy/grafana/provisioning/dashboards/dashboards.yaml.md`
    - `walkthrough/deploy/grafana/dashboards/auth-events.json.md`
    - `walkthrough/tests/integration/test_summaries.py.md`
    - `walkthrough/tests/integration/test_dashboard_queries.py.md`
    - `walkthrough/tests/unit/test_summaries.py.md`
    - `walkthrough/tests/unit/test_dashboard_json.py.md`
    - M7 sections in: `simulator/scenarios.py.md` (spray), `simulator/__main__.py.md`,
      `pipeline/db.py.md`, `pipeline/config.py.md`, `pipeline/__main__.py.md`,
      `docker-compose.yml.md`, `.env.example.md`, `tests/unit/test_simulator.py.md`,
      `tests/unit/test_config.py.md`, `tests/dags/test_dag_integrity.py.md`
    Then the project's ADR 0027 and the RUNBOOK's "Summaries and the dashboard" section.
12. `milestones/M8-summary.md` (measured numbers, and a finding), then the M8 walkthroughs:
    - `walkthrough/bench/m8/common.py.md` (ground truth, percentiles)
    - `walkthrough/bench/m8/reconcile.py.md` (the check everything else relies on)
    - `walkthrough/bench/m8/session.sh.md`
    - `walkthrough/bench/m8/run_stats.py.md`
    - `walkthrough/bench/m8/inject.py.md` (bad and late events)
    - `walkthrough/bench/m8/backfill.py.md` (backfill and crash on real data)
    - `walkthrough/bench/m8/dashboard_queries.py.md`
    - M8 section in `walkthrough/pyproject.toml.md`
    Then the project's `bench/results/2026-12-23-m8-measurements/README.txt` and the
    README's "Measured results".
13. `milestones/M9-summary.md` (the spike fix and the finish), then:
    - M9 sections in `walkthrough/simulator/scenarios.py.md`,
      `walkthrough/simulator/__main__.py.md` and
      `walkthrough/tests/unit/test_simulator.py.md`
    - `walkthrough/bench/m8/detections.py.md`
    Then the project's `docs/SYSTEM_DESIGN.md`, ADR 0028,
    `bench/results/2026-12-23-m9-spike-crowd/README.txt` and `docs/demo.gif`.
    Then the deploy kit: `walkthrough/deploy/vm/setup.sh.md`,
    `walkthrough/deploy/vm/make_env.py.md`,
    `walkthrough/sql/006_dashboard_limits.sql.md`, the project's
    `docs/DEPLOY_VM.md` and ADR 0029.
14. `INTERVIEW_PREP.md`: the story, the 30-second, 2-minute and 10-minute
    versions, the demo script, 75 questions and the resume bullets.
