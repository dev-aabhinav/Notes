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
6. `INTERVIEW_PREP.md`: grows each milestone.
