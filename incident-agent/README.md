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
5. `INTERVIEW_PREP.md`: grows every milestone.
