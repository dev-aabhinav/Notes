# incident-agent learning notes

Notes for https://github.com/dev-aabhinav/incident-agent.

## Reading order
1. `GLOSSARY.md`: the hospital analogy first, then skim the terms.
2. `milestones/M0-summary.md`: what was decided and why, plus interview questions.
3. In the project repo: `docs/ARCHITECTURE.md`, then these ADRs, which carry the core ideas:
   1. 0003 (LangGraph: a workflow with an LLM inside, not an LLM in charge)
   2. 0017 (recommend only)
   3. 0008 (checking claims)
   4. 0007 (hybrid retrieval)
   5. 0018 (separate databases)

   Read the other thirteen after them.
4. `walkthrough/`, which mirrors the project's paths:
   1. `tests/test_repo_rules.py.md` (the only real code so far)
   2. `scripts/check.sh.md`, then `.github/workflows/ci.yml.md`
   3. `pyproject.toml.md`
   4. `.env.example.md`
   5. `packages.md`
5. `milestones/M1-summary.md`, then the M1 walkthroughs:
   1. `docker-compose.yml.md` (the whole building on one page)
   2. `simulator/people.py.md`, `keycloak.py.md`, **`traffic.py.md`** (async tasks), `__main__.py.md`
   3. **`deploy/prometheus/rules/alerts.yml.md`** (PromQL: the most important), then `tests/alerts_test.yml.md` and `prometheus.yml.md`
   4. `deploy/alloy/config.alloy.md`, `deploy/loki/loki.yml.md` (LogQL), `deploy/alertmanager/alertmanager.yml.md`
   5. `deploy/keycloak/demo-realm.json.md`, `deploy/postgres/create-metrics-user.sh.md`, `deploy/toxiproxy/Dockerfile.md`
   6. `scripts/`, `eval/baseline.py.md`, then the three test pages

   Then ADRs 0019 to 0022 and `docs/RUNBOOK.md` in the project repo.
6. `milestones/M2-summary.md`, then the M2 walkthroughs:
   1. **`chaos/catalogue.py.md`** (the twelve faults: the most important), then `system.py.md` and `inject.py.md`
   2. `simulator/attack.py.md`, `eval/verify_faults.py.md`, `tests/test_chaos.py.md`

   Then ADR 0023 and `docs/EVALUATION.md` in the project repo.
7. `milestones/M3-summary.md`, then the M3 walkthroughs, in the order in which an alert travels:
   1. **`app/main.py.md`** (FastAPI, background tasks), **`app/incidents.py.md`** (grouping, transactions, the lock)
   2. `app/models.py.md`, `app/db.py.md`, `app/migrations/001_incidents.sql.md` (data model), `app/config.py.md`
   3. `tools/gather.py.md`, `tools/evidence.py.md`, `tools/http.py.md`
   4. **`tools/prometheus.py.md`** and **`tools/loki.py.md`** (PromQL and LogQL), `tools/keycloak.py.md`
   5. The tests: `test_tools.py.md`, `test_recorded.py.md`, `test_app.py.md`, `integration/test_incidents.py.md`

   Then ADRs 0024 to 0026 and `docs/API.md` in the project repo.
8. `milestones/M4-summary.md`, then the M4 walkthroughs, in the order in which a question travels:
   1. `runbooks/README.md`, `rag/chunks.py.md`, **`rag/models.py.md`** (embeddings and the re-ranker)
   2. `app/migrations/002_knowledge.sql.md`, `rag/index.py.md`
   3. `rag/question.py.md`, **`rag/search.py.md`** (the most important)
   4. **`eval/retrieval.py.md`**, `eval/retrieval_labels.py.md`, `eval/collect_incidents.py.md`
   5. `scripts/temporary_postgres.py.md` and the tests: `test_rag.py.md`, `fakes.py.md`, `integration/test_search.py.md`

   Then ADRs 0005 to 0007 and 0027, and `docs/RAG.md` in the project repo.
9. `milestones/M5-summary.md`, then the M5 walkthroughs:
   1. **`agent/graph.py.md`** (LangGraph: state, nodes, edges, fallbacks)
   2. **`agent/diagnosis.py.md`** (structured output), `agent/recommend.py.md` (the allowed list)
   3. `agent/prompt.py.md`, `agent/llm.py.md`, `app/migrations/003_diagnosis.sql.md`
   4. `tests/test_agent.py.md`

   Then ADR 0028 and `docs/AGENT_DESIGN.md` in the project repo.
10. `milestones/M6-summary.md`, then the M6 walkthroughs:
   1. **`verify/claims.py.md`** (the claim check), `eval/grounding.py.md` (how good it is)
   2. **`agent/budget.py.md`**, `tools/redact.py.md`
   3. `app/migrations/004_verification.sql.md`, `tests/test_verify.py.md`

   Then `docs/GROUNDING.md`, `docs/SAFETY.md` and ADR 0029 in the project repo.
11. `milestones/M7-summary.md`, then the M7 walkthroughs:
   1. **`web/overview.md`** (the UI in five ideas)
   2. **`app/notify.py.md`**, `app/notes.py.md`
   3. `app/migrations/005_people.sql.md`, `deploy/chat/receiver.py.md`, `tests/test_notify.py.md`
   4. The new parts in `app/main.py.md`, `app/incidents.py.md` and `rag/index.py.md`

   Then ADR 0012 and 0030 in the project repo.
12. `milestones/M8-summary.md`, then the M8 walkthroughs:
   1. **`eval/record.py.md`** (measuring), **`eval/diagnosis.py.md`** (the exam)
   2. `eval/stopwatch.py.md`, `eval/dashboard.py.md`, `tests/test_evaluation.py.md`

   Then ADR 0031 and `docs/EVALUATION.md` in the project repo.
13. `milestones/M9-summary.md`: what is finished, what is open, the headline numbers.
14. **`INTERVIEW_PREP.md`**: explanations for 30 seconds, 2 and 10 minutes, the demo script, 50 questions, resume bullets.
