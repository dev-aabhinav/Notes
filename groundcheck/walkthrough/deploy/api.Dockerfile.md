# `deploy/api.Dockerfile`: the API container image

## What it is for
**Analogy.** A shipping container that holds the whole desk, already set up: furniture, staff and rulebook. Any port (laptop, CI, cloud) can unload it and the desk works the same way.

**Technical.** Instructions to build a Docker *image*: a snapshot of a filesystem with Python, our dependencies and our code, plus the command to start the API. A running image is a *container*.

## Concepts introduced here

### Layers and caching
Each instruction (`COPY`, `RUN`) creates a layer. Docker reuses a layer if its inputs are unchanged. So we copy `pyproject.toml` + `uv.lock` and install dependencies **before** copying the code: editing `api/main.py` invalidates only the cheap final layers, not the slow dependency install.

### Multi-stage builds
Two `FROM` lines = two stages. Stage `build` has pip and uv and does the installing. Stage `runtime` starts fresh from a clean Python image and copies only `/app` (code + `.venv`) out of `build`. The final image carries no build tools, which makes it smaller and gives attackers less to work with.

### Non-root user
By default containers run as root. `useradd ... app` + `USER app` means a compromised process cannot modify system files in the container.

### HEALTHCHECK
Docker runs the command every 30 s; if it fails, the container is marked unhealthy. Compose and platforms use this to know when the app is ready or broken. We use Python's `urllib` because slim images have no `curl`.

## Line by line
| Line(s) | What and why |
|---|---|
| `FROM python:3.12-slim AS build` | Official Debian-based Python, "slim" variant (no compilers or docs). Matches `.python-version`. |
| `RUN pip install --no-cache-dir "uv>=0.11,<0.12"` | Install uv, pinned to the minor version that wrote `uv.lock`. I first used `COPY --from=ghcr.io/astral-sh/uv`, but that registry's download host was blocked in my build environment; installing from PyPI works everywhere and is easier to read. |
| `WORKDIR /app` | All following paths are relative to `/app`. |
| `ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy` | Pre-compile `.pyc` files (faster start-up). Copy files instead of hard-linking from uv's cache, because cache and target are on different layers. |
| `COPY pyproject.toml uv.lock ./` then `uv sync --frozen --no-dev --no-install-project` | Install only third-party dependencies. `--frozen` uses the lock file exactly; `--no-dev` skips pytest etc.; `--no-install-project` because our code is not copied yet. |
| `COPY README.md`, `groundcheck`, `api` then `uv sync --frozen --no-dev` | Add our code and install the project itself. README is needed because `pyproject.toml` references it. |
| `FROM python:3.12-slim AS runtime` | Fresh, clean stage. |
| `RUN useradd --create-home --uid 1000 app` | Unprivileged user. |
| `COPY --from=build --chown=app:app /app /app` | Take only the finished app and venv, owned by `app`. |
| `USER app` | Everything after runs as `app`. |
| `ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1` | Use the venv's Python and `uvicorn` by default; unbuffered output so logs appear immediately in `docker logs`. |
| `EXPOSE 8000` | Documentation: the app listens on 8000. |
| `HEALTHCHECK ... /health` | See above. `--start-period=10s` gives the app time to boot before failures count. |
| `CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]` | Start the server. `0.0.0.0` = listen on all interfaces; `127.0.0.1` would be unreachable from outside the container. The JSON array form runs uvicorn directly (no shell), so it receives stop signals properly. |

## How it was verified in M0
Built and run locally with `docker compose up`: api, postgres and redis all reported healthy and `curl localhost:8000/health` returned `{"status":"ok","version":"0.1.0","demo_mode":true}`. My sandbox needed its proxy certificate injected for the build, so I built a local-only copy of this Dockerfile with two extra lines for the certificate; the committed file is unchanged and CI builds it as-is.

## What would break if removed…
- Dependency layer before code layer: every code edit would re-download every dependency (minutes instead of seconds).
- `--host 0.0.0.0`: the container would run but nothing outside it could connect.
- `USER app`: works, but runs as root (security finding in any review).


## M9 changes: production-ready image

**Desk analogy.** Before M9 the fact-checker fetched reference books from the library on their first morning at a new office. Now the books are packed into the moving box (the image), so the desk works the moment it is unpacked, even with no road to the library (no network).

```mermaid
flowchart LR
    B["build stage<br/>uv sync"] --> P["python -m api.prefetch_models<br/>downloads 2 pinned models<br/>runs one tiny check"]
    P --> R["runtime stage<br/>copies /app (venv + models)"]
    R --> E["ENV HF_HUB_OFFLINE=1<br/>GROUNDCHECK_MODEL_DIR=/app/models"]
    E --> C["CMD sh -c exec uvicorn … --port ${PORT:-8000}"]
```

**Block by block.**
- `ENV GROUNDCHECK_MODEL_DIR=/app/models` then `RUN … api.prefetch_models` (build stage):
  - the models land inside `/app`, which the runtime stage already copies;
  - if a model file is corrupt or a revision vanished, the build fails instead of the first user request.
- `HF_HUB_OFFLINE=1` (runtime): the Hugging Face library reads only its local cache. The container never reaches out at start. That is faster, works on hosts with no outbound network, and the model bytes cannot change after release.
- `CMD ["sh", "-c", "exec uvicorn … --port \"${PORT:-8000}\""]`:
  - Hosting platforms (Fly, Render, Cloud Run) tell the app its port in `$PORT`. JSON-form CMD does not expand variables, so a shell does.
  - `exec` replaces the shell with uvicorn, so uvicorn is PID 1 and receives SIGTERM directly for a clean shutdown.
- `HEALTHCHECK … --start-period=30s`: uses the same `$PORT`, and gives the process time to start before failures count.

**Measured** (`bench/results/2026-12-19_container_footprint`):

| Measure | Value |
|---|---|
| Image | 910 MB uncompressed (models 180 MB, venv 291 MB) |
| `/health` | 1.1 s after `docker run` |
| `/ready` | 2.2 s |
| Memory | 665 MiB after start, 679 MiB peak over 30 real checks |

**Why memory is 680 MiB and not lower.** The NLI model alone is about 510 MiB once ONNX Runtime optimises its graph. Turning optimisation off saved 240 MiB but changed the scores (0.9852 → 0.9832 on a probe), so the published evaluation would no longer describe production. I kept it.

**Local builds in this sandbox** needed a proxy certificate. That was handled with a scratch copy of the Dockerfile and `--build-context`, never committed: the real Dockerfile has nothing environment-specific.
