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
6. `INTERVIEW_PREP.md`: grows every milestone.
