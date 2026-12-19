# `.github/workflows/ci.yml`: continuous integration

## What it is for
**Analogy.** A proof-reader who checks every page the moment it is handed in: spelling (lint), grammar rules (types), facts against the style book (tests), and that the page still fits in the printing press (Docker build). A page that fails does not go to print.

**Technical.** A GitHub Actions workflow. On every push to `main` and every pull request, GitHub starts fresh Ubuntu virtual machines and runs our checks. The commit gets a green tick or a red cross.

## Concepts
- **Workflow / job / step:** a workflow has jobs (run in parallel on separate machines); a job has steps (run in order). A failing step fails the job.
- **`uses:`** runs a reusable *action* published by someone else (`actions/checkout` clones the repo; `astral-sh/setup-uv` installs uv). `@v4`/`@v6` pin the major version.
- **`run:`** runs a shell command.

## Block by block
| Block | What and why |
|---|---|
| `on: push: branches: [main]` and `pull_request` | When to run. |
| `concurrency` + `cancel-in-progress: true` | If I push twice quickly, the older run is cancelled. Saves CI minutes, and only the latest commit's result matters. |
| Job `python` | `checkout` → `setup-uv` (with cache so dependencies download once) → `uv sync --locked` (fails if the lock is stale) → `ruff check` → `ruff format --check` (fails if code is not formatted; it does not reformat in CI) → `mypy` → `pytest`. Ordered cheapest first, so simple mistakes fail fast. |
| Job `docker` | Builds the API image without pushing it. Proves the Dockerfile still works after every change. Deployment is added in M9. |

## Why tests never call the network
CI must be deterministic and free: no API keys in CI, no flaky external services. From M2 on, LLM calls are replaced by a fake client in unit tests.

## What would break if removed…
- `--locked`: CI could pass with different dependency versions than the lock file, so "works in CI" would not mean "works in the Docker image".
- The docker job: a Dockerfile break would only be discovered at deploy time.


## M9 changes: CI/CD

```mermaid
flowchart LR
    P["python"] --> G{"all green?"}
    S["services"] --> G
    W["web"] --> G
    E["eval-smoke"] --> G
    D["docker: build + offline health"] --> G
    G -->|"push to main"| DW["deploy-web"]
    DW --> GATE{"VERCEL_TOKEN set?"}
    GATE -->|no| SKIP["print skipped, pass"]
    GATE -->|yes| V["vercel pull · build · deploy --prod"]
    V --> LIVE["curl live pages, grep content"]
```

- **`eval-smoke`:** runs `eval/smoke_check.py` (see `walkthrough/eval/scripts.md`, M9).
- **`docker`:** builds the image (models baked in), then runs it with `--network none`. Inside the container it polls `/health`, prints `/ready`, posts one `/check` and asserts the claim is `supported`. On failure it prints `docker logs`. This is the production image doing real work with no network at all.
- **`deploy-web`:**
  - `if:` main and push only, so pull requests never deploy.
  - `needs:` all five jobs, so nothing deploys unless everything passed.
  - **Secrets gate:** GitHub does not allow `secrets` in a job-level `if`, so the first step reads `VERCEL_TOKEN` from `env` and writes `enabled=true/false` to `$GITHUB_OUTPUT`. Every later step has `if: steps.gate.outputs.enabled == 'true'`. Without secrets the job passes and says why, instead of failing every push.
  - **Vercel CLI `pull` / `build --prod` / `deploy --prebuilt --prod`:** the build happens in CI, on code that just passed the checks, and the exact output is uploaded.
  - **Live check:** `curl -fsS` fails on any HTTP error. The `grep -q` lines check that the check page shows the no-API notice, the examples list has the satire example, and the dashboard has "Macro-F1".
