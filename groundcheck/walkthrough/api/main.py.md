# `api/main.py` (and `api/__init__.py`): the FastAPI application

## What this file is for
**Analogy.** The front counter of the fact-checking desk. People hand drafts across the counter and get reports back. In M0 the counter only answers one question: "are you open?"

**Technical.** Creates the FastAPI `app` object and the `GET /health` endpoint. `uvicorn` (an ASGI server) imports `api.main:app` and serves it over HTTP. `POST /check` is added in M6. `api/__init__.py` only makes `api` a package.

**Where it sits.** The outermost layer. It imports the library (`groundcheck`), never the other way round (ADR 0005).

```mermaid
sequenceDiagram
    participant C as Client (curl / Docker healthcheck / platform)
    participant U as uvicorn
    participant F as FastAPI app
    C->>U: GET /health
    U->>F: ASGI call
    F->>F: health() → Health model
    F-->>U: JSON {"status":"ok","version":"0.1.0","demo_mode":true}
    U-->>C: 200 OK
```

## Concepts introduced here

### HTTP API and endpoints
An HTTP API is a program that answers requests like `GET /health` or `POST /check` with (usually) JSON. Like Express in MERN: `app.get("/health", (req, res) => res.json({...}))`. In FastAPI the equivalent is a decorated Python function.

### Decorators (`@app.get("/health")`)
A decorator is a function that takes your function and registers or wraps it. `@app.get("/health", ...)` tells FastAPI "when a GET request for /health arrives, call `health()`". Same idea as `app.get(path, handler)` in Express, written above the function.

### `response_model=Health`
FastAPI validates the returned object against `Health` and builds the JSON from it. It also documents the response shape in the auto-generated OpenAPI docs at `/docs`. If a later change returned a wrong field, it would fail loudly instead of sending clients unexpected JSON.

### ASGI and uvicorn
ASGI is the standard interface between Python async web apps and servers (like a contract between Express and Node's HTTP server). uvicorn is the server process that listens on a port and calls the app.

### `def` vs `async def` endpoints
FastAPI runs plain `def` endpoints in a thread pool, so slow, blocking work (like running an ML model on the CPU) does not freeze other requests. `async def` runs on the event loop and must never block. We use `def` here and will keep `def` for model-heavy endpoints unless load tests (M6) say otherwise.

## Block by block
- Module docstring: how to run it locally (`uv run uvicorn api.main:app --reload`; `--reload` restarts on file changes, development only).
- `app = FastAPI(title=..., version=__version__, description=...)`: these strings appear on the `/docs` page; the version comes from the package so it is never hand-typed twice.
- `class Health(BaseModel)`: the response shape. A separate class (not a dict) so it is typed and documented.
- `health()`: reads settings and returns status, version and demo mode. The docstring states the key design choice: it touches **no database or model**. It is a *liveness* check ("the process is up"). If it checked Postgres, a database blip would make the platform think the API is dead and restart it in a loop. A separate *readiness* check that tests dependencies can be added in M6/M9.

## Tests (`tests/test_api_health.py`)
- `TestClient(app)` calls the app in-process (no real server or port), so the test is fast and deterministic.
- `test_health_returns_ok`: status 200, `status == "ok"`, version matches the package, `demo_mode` is a bool.
- `test_package_version_matches_pyproject`: reads `pyproject.toml` with `tomllib` (standard library TOML parser) and compares versions.

## What would break if removed…
- `response_model=Health`: still works today, but the docs lose the schema and a future wrong return value would not be caught.
- Reporting `demo_mode`: the frontend (M7) uses it to show a "demo mode" banner; ops can also confirm a deploy's mode in one request.
