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
