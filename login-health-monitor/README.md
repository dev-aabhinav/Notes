# login-health-monitor learning notes

Notes for https://github.com/dev-aabhinav/login-health-monitor.

## Reading order
1. `GLOSSARY.md`: the hostel analogy first, then skim the terms.
2. `milestones/M0-summary.md`: what was decided and why, plus interview questions.
3. In the project repo: `docs/ARCHITECTURE.md`, then ADRs 0006, 0007, 0008 and 0003. Those four carry the core ideas; read the other nine after them.
4. `walkthrough/`, which mirrors the project's paths:
   1. `prometheus/prometheus.yml.md` (scraping, targets, intervals)
   2. `prometheus/rules/availability.yml.md` (first alert, `up`, `for:`)
   3. `prometheus/tests/availability_test.yml.md` (testing an alert)
   4. `tests/test_repo_rules.py.md`
   5. `scripts/check.sh.md`, then `.github/workflows/ci.yml.md`
   6. `pyproject.toml.md`
   7. `.env.example.md`
5. `milestones/M1-summary.md`, then the M1 walkthroughs:
   1. `docker-compose.yml.md`, `keycloak/demo-realm.json.md`
   2. `simulator/pattern.py.md`, `people.py.md`, `keycloak.py.md`, `__main__.py.md`
   3. `collector/events.py.md`, `keycloak.py.md`, **`store.py.md`** (the most important), `__main__.py.md`
   4. `tests/collector-and-simulator-tests.md`, `scripts/reconcile-and-smoke.md`
   Then ADRs 0014 and 0015 in the project repo.
6. `milestones/M2-summary.md`, then the M2 walkthroughs:
   1. **`prometheus/rules/login_recording.yml.md`** (`rate`, histograms, percentiles: the most important), then its test
   2. `prometheus/prometheus.yml.md`, section "Added in M2"
   3. `grafana/build.py.md`, `grafana/provisioning.md`, `scripts/check_dashboards.py.md`
   4. `keycloak-db-and-events-db-users.md`, and the M2 sections of `docker-compose.yml.md` and `collector/__main__.py.md`
   Then ADRs 0016 to 0018 and `docs/MONITORING.md` in the project repo.
7. `milestones/M3-summary.md`, then the M3 walkthroughs:
   1. `prometheus/rules/availability.yml.md` again (rewritten in M3), then **`login_alerts.yml.md`**
   2. **`alertmanager/alertmanager.yml.md`** (grouping and inhibition)
   3. `prometheus/tests/availability_test.yml.md`, `scripts/alert-tests.md`
   4. `receiver/__main__.py.md`, `tests/dashboard-and-receiver-tests.md`
   Then ADRs 0019 and 0020 and `docs/ALERTING.md` in the project repo.
8. `milestones/M4-summary.md`, then the M4 walkthroughs:
   1. **`anomaly/baselines.py.md`** (z-score, median, MAD, seasonality: the most important)
   2. `anomaly/detectors.py.md`, `anomaly/store-and-main.md`
   3. `prometheus/rules/anomaly_alerts.yml.md`, then its test
   4. `tests/anomaly-tests.md`, `anomaly/backfill-and-attack.md`
   Then ADR 0021 and `docs/ANOMALY_DETECTION.md` in the project repo.
9. `milestones/M5-summary.md`, then the M5 walkthroughs:
   1. **`chaos/runner.py.md`** (how to time a fault honestly), `chaos/scenarios-and-stack.md`
   2. `toxiproxy/Dockerfile.md`, `tests/chaos-tests.md`
   Then ADR 0009 again and `docs/CHAOS.md` in the project repo.
10. `milestones/M6-summary.md`, then the M6 walkthroughs:
    1. **`bench/detection.py.md`** (where the seconds go), `bench/report-and-copies.md`
    2. `tests/bench-tests.md`, and "Changed in M6" in `prometheus/rules/login_alerts.yml.md`
    Then ADRs 0022 and 0023 and "Measured detection times" in `docs/CHAOS.md`.
11. `milestones/M7-summary.md`, then the M7 walkthroughs:
    1. **`bench/quality-and-labelled.md`** (precision and recall), `tests/quality-tests.md`
    2. `bench/overhead-p95-week.md`
    Then ADR 0024, "How good is it?" in `docs/ANOMALY_DETECTION.md` and the last two sections of `docs/MONITORING.md`.
12. `milestones/M8-summary.md`: what was finished at the end, and what is still open.
13. **`INTERVIEW_PREP.md`**: explanations, demo script, 50 questions, true stories and resume bullets. Read it last, then practise aloud.
