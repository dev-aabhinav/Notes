# `api/main.py` (and `api/__init__.py`): the FastAPI application

## What this file is for
**Analogy.** The front desk. It:
- counts visitors at the door (rate limit);
- sends a runner for archive copies of pasted links;
- lets only a few drafts onto the desk at once (the models are CPU-bound);
- keeps the petty-cash ledger (the daily LLM budget);
- files the finished memo (saved checks) and hands back a reference number for sharing.

**Technical.** `create_app(services)` builds the FastAPI app with four endpoints. `app = create_app()` at the bottom is what `uvicorn api.main:app` serves. The library (`groundcheck`) never imports the API (ADR 0005). In M0 this file had only `/health`; M6 added the rest.

| Endpoint | Purpose |
|---|---|
| `GET /health` | **Liveness**: the process is up. Touches no database or model on purpose. |
| `GET /ready` | **Readiness**: loads the verifier if needed; reports Redis / Postgres / memory, the verifier, mode, and today's spend. `status: "degraded"` when a fallback is in use. |
| `POST /check` | Answer + 1–5 sources → `{id, report}` |
| `GET /checks/{id}` | A saved check, for share links (404 if unknown or older than 30 days) |

```mermaid
sequenceDiagram
    participant C as Client
    participant A as POST /check
    participant RL as Rate limiter
    participant F as Fetcher
    participant S as Semaphore (2 slots)
    participant K as Checker
    participant DB as Check store
    C->>A: answer + sources
    A->>RL: hit(client ip)
    RL-->>A: allowed? (else 429 + Retry-After)
    A->>F: fetch URL-only sources (parallel)
    A->>S: acquire (wait up to 30 s, else 503)
    A->>K: check(answer, inputs)
    K-->>A: CheckReport
    A->>S: release
    A->>DB: save → id (a failure is logged, the report is still returned)
    A-->>C: {id, report}
```

## Concepts introduced here

### Liveness vs readiness
The platform restarts a container whose *liveness* check fails. If `/health` checked Postgres, a database blip would cause a restart loop that fixes nothing. *Readiness* answers "can this instance do useful work, and how?", so it may touch dependencies.

### `def` endpoints and the thread pool
Model inference is CPU-bound and blocking. FastAPI runs plain `def` endpoints in a thread pool, so the event loop stays free. ONNX Runtime releases the GIL during inference, so threads can really run in parallel.

### Semaphore as a concurrency cap
`threading.BoundedSemaphore(max_concurrent_checks=2)`: at most 2 checks run the models at once on a 4-CPU machine. Further requests wait up to `queue_timeout_seconds` (30), then get **503 + Retry-After**. Without it, 20 simultaneous requests would each get 1/20 of the CPU, and *all* of them would be slow or time out. With it, some succeed quickly and the rest are told honestly to come back. "Bounded" means releasing more times than acquired raises an error, which catches bugs.

### Fail open vs fail closed
- **Rate limiter broken → fail open** (allow): a broken counter must not lock out every user, and the worst case is some extra free-tier traffic.
- **Spend ledger unreadable → fail closed**: `_safe_spent` returns the full budget, so no paid call is made. The worst case is the free path, never an unbounded bill.

### Dependency injection with a `Services` dataclass
Everything a request needs (settings, backends, verifier factory, fetcher, LLM factory) sits in one object, built once by `default_services` or by a test. Tests pass fakes, so no models, Redis or network are needed. The `lifespan` context builds it at start-up.

## Block by block
- **`Services.verifier`**: lazy, with *double-checked locking* (check, lock, check again). Two simultaneous first requests therefore load the model only once.
- **CORS**: browsers block a page on another origin (the M7 frontend) from calling the API unless the API allows that origin. We allow only `cors_origins` (default `http://localhost:3000`), only GET and POST, and only the `Content-Type` header.
- **`check()`**, in order:
  1. rate limit;
  2. load sources (fetching happens *before* taking a semaphore slot, because waiting on the network should not hold a CPU slot);
  3. acquire a slot;
  4. build the checker;
  5. run;
  6. record spend in a `finally` (money spent on a failed check is still spent);
  7. release the slot;
  8. save;
  9. log one line.
- **Logging**: numbers only (id, claims, sources, seconds, cache hits, cost). **No answer text in logs**, because users may paste private material.
- **`get_check`**: rejects anything that is not 32 lowercase hex characters *before* touching the database. That is cheap, and it means arbitrary strings never reach SQL (the query is parameterised anyway).
- **`_client_key`**: the client's IP. `X-Forwarded-For` is trusted only when `trust_proxy_headers` is on. Otherwise anyone could send a fake header and get a fresh rate limit on every request. Behind our own proxy (M9), the left-most address is the original client.
- **`_load_sources`**:
  - source *i* gets id `str(i)` counting from 1, to match "[i]" in the answer;
  - text wins over URL when both are given (the URL then only feeds credibility);
  - fetched in parallel with a `ThreadPoolExecutor`; the fetcher spaces out requests to the same host.
- **`_build_checker`**:
  - **Free path** (the default and the demo): rule-based extractor + NLI.
  - **Paid path**: only when `llm_enabled` (key set and demo mode off) *and* budget remains. It wraps one `BudgetedClient` per request, capped at today's remaining money, and builds `LLMClaimExtractor` + `CascadeVerifier`.
  - **Known overshoot**: concurrent requests each see the same "remaining" amount, so together they can exceed the cap by up to one request's spend each. With 2 slots and a small cap that is accepted, and written down in ADR 0032.
- **`_CacheWithTTL`**: forces the configured TTL whatever the caller passes, so the setting cannot be bypassed.

## Python worth knowing
- `@asynccontextmanager` for `lifespan`: code before `yield` runs at start-up, code after it at shutdown.
- `holder: dict[str, Services]`: a closure-friendly box for an object created later, at start-up.
- `# fmt: skip`: keeps a hand-formatted call on one or two lines.

## What would break if removed…
- Semaphore: overload makes every request slow instead of some quick and some told to retry.
- `finally` around spend: failed checks that spent money would not be recorded, and the cap would leak.
- `trust_proxy_headers` gate: rate limits could be bypassed with one header.
- The id format check: harmless today, but it is cheap defence in depth.

## Tests (`tests/test_api.py`, 14 tests, all with fakes)
- a report plus a share id;
- URL-only sources fetched and failures reported;
- a repeat served from the cache;
- invalid requests → 422;
- 429 with `Retry-After`;
- `X-Forwarded-For` trusted only when configured;
- bad or unknown ids → 404;
- `/ready` contents;
- paid path records spend and stops at the cap;
- demo mode never builds a paid client;
- a failed save still returns the report;
- busy → 503;
- plus the M0 `/health` tests.
