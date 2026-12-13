# M0 summary: repo setup and decisions

Date: 2026-12-13. Repo: https://github.com/dev-aabhinav/groundcheck (commits `c2c771a` … `main`).

## What was built and why

| Piece | Why |
|---|---|
| Repo skeleton: `groundcheck/`, `api/`, `tests/`, `eval/`, `bench/`, `web/`, `deploy/`, `docs/` | One folder per concern; the library never imports the API, so the eval harness tests exactly the served code (ADR 0005). |
| `pyproject.toml` + `uv.lock` (uv) | Reproducible installs everywhere; runtime vs dev dependencies split (ADR 0003). |
| `groundcheck/schemas.py` | The shared "forms" every stage uses: `Claim`, `Source`, `Passage`, `Verdict`, `Span`, `Label`. Immutable and strictly validated so bad data fails loudly and early. |
| `groundcheck/config.py` | All settings from `GROUNDCHECK_*` env vars; secrets hidden; **demo mode on by default** so nothing costs money by accident. |
| `api/main.py` | FastAPI app with a liveness check, `GET /health`. |
| 19 unit tests | Every validation rule, the config defaults and the health endpoint. |
| Dockerfile (multi-stage, non-root) + Docker Compose (API, Postgres 16, Redis 7) | Same container locally and in production; the target architecture runs from day one. Verified: all three services healthy and `/health` answered. |
| GitHub Actions CI | ruff, ruff format, strict mypy, pytest, Docker build on every push. |
| 20 ADRs + `ARCHITECTURE.md` (6 Mermaid diagrams, all render-checked) + README | Every decision written down with rejected alternatives before building. |

Nothing was measured in M0, so the README says "not measured yet".

## Key design decisions and trade-offs
1. **Three labels** (supported / contradicted / not enough info), matching FEVER and NLI (ADR 0007). Trade-off: no "partially supported"; we handle partial support by splitting claims more finely.
2. **Claims keep a span into the original answer**, never trusting an LLM's own offsets (ADR 0008). Costs a little bookkeeping; makes highlighting reliable.
3. **NumPy exact search instead of FAISS** (ADR 0014): the one change to the suggested stack. Per-request indexes hold a few hundred vectors; a single matrix multiply is exact and dependency-free.
4. **LLM provider: proposed, not accepted** (ADR 0013). Proposed: Claude Haiku 5.5 (cheapest current Claude model, structured JSON output) behind an interface with a fake for tests. Needs your approval before any paid call.
5. **Hosting deferred to M9** (ADR 0019) so it is chosen on that month's real prices and measured memory use.
6. **Safe defaults**: demo mode on, no key → zero spending; `SecretStr` for the key; `.env` git-ignored.
7. **Strictness everywhere**: frozen models, `extra="forbid"`, strict mypy, warnings-as-errors in pytest. Trade-off: a bit more typing; in return, mistakes surface at the earliest point. (Warnings-as-errors already caught Starlette's `httpx` deprecation in M0.)

## How to run it

```bash
cd groundcheck
uv sync                                   # install
uv run pytest                             # 19 tests
uv run ruff check . && uv run ruff format --check . && uv run mypy
uv run uvicorn api.main:app --reload      # http://localhost:8000/health and /docs
docker compose up --build                 # full stack
```

## 10 interview questions with model answers

1. **Why did you write the evaluation plan and ADRs before any ML code?**
   Because the project's claims are numbers. If I build first, I end up choosing metrics that flatter what I built. Writing the label scheme, the datasets and the "every number comes from a results folder" rule first keeps the evaluation honest, and the ADRs make each choice defensible.

2. **Why three labels and not just supported/unsupported?**
   "The source says the opposite" and "the source does not mention it" are different failures: one means the answer is wrong according to its own source, the other means it is unsupported. They need different fixes and contradictions deserve a stronger warning. Three labels also line up with FEVER and with NLI model outputs.

3. **Why are your data models immutable?**
   A claim passes through extraction, retrieval, verification and reporting. Immutability guarantees no stage changes it under another stage, and frozen Pydantic models are hashable, which I need for cache keys on claim–passage pairs.

4. **How do you make sure the UI highlights the right text when an LLM rewrites claims?**
   Every claim carries a span into the original answer. The LLM returns which sentence a claim came from, and I take the span from my own sentence splitter, never from offsets the model produces. The UI highlights the span, not the claim text.

5. **Why FastAPI?**
   The pipeline already uses Pydantic models; FastAPI uses the same models for request validation, response serialisation and OpenAPI docs. So the API is a thin layer and its documentation cannot drift from the code. Flask would need a separate schema library.

6. **Your health endpoint doesn't check the database. Isn't that a weaker check?**
   It is a liveness check on purpose. If it checked Postgres, a brief database outage would make the platform restart healthy API containers in a loop. Dependency checks belong in a separate readiness check, which I add when the API actually uses the database.

7. **How do you keep secrets out of the repo and out of logs?**
   Configuration comes only from environment variables; `.env` is git-ignored and `.env.example` holds safe placeholders. The API key is a `SecretStr`, so it prints as asterisks. The Docker build context excludes `.env`, so it cannot end up in an image layer.

8. **How do you stop the app from spending money by accident?**
   Demo mode is on by default and LLM calls require both a key and demo mode off, checked in one property. Later milestones add a cascade (LLM only for uncertain claims), caching, per-user rate limits and a daily budget cap enforced before every paid call.

9. **Why NumPy instead of FAISS for vector search?**
   I sized the problem: each request indexes only its own sources, a few hundred vectors. Exact search is one matrix multiplication at that size, with no approximation error and no compiled dependency. FAISS pays off for millions of vectors in a shared index, which this design does not have.

10. **What does your CI do, and why `uv sync --locked`?**
    Lint, format check, strict type check, tests and a Docker image build on every push. `--locked` fails if the lock file is out of date, so CI and the Docker image always use exactly the versions I tested, never a fresh resolution.

## 5 teach-back questions for you (answer in chat)

1. In your own words, using the fact-checking desk analogy, what are a `Claim`, a `Passage` and a `Verdict`, and why does a `Claim` store a `source_span` as well as its `text`?
2. What exactly happens if someone creates `Span(start=10, end=4)`? Which line of code stops it, and what would go wrong in the product if that line were deleted?
3. Explain the difference between `extra="forbid"` in `schemas.py` and `extra="ignore"` in `config.py`. Why is each the right choice in its file?
4. Walk me through why the Dockerfile copies `pyproject.toml` and `uv.lock` and installs dependencies *before* copying the `groundcheck/` and `api/` folders.
5. Under exactly what conditions will GroundCheck call a paid LLM API, according to the M0 code? Name the setting(s) and the property involved, and say what the defaults are.
