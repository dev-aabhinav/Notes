# M6 summary: the whole check as a library call and as an HTTP API

Date: 2026-12-16. Repo commits, in order:
- `34a2454`: claim-extraction fix;
- `41b3b32`: cache and fetcher;
- `74569c3`: pipeline and report;
- `c8e0f5f`: API and backends;
- `90e3cf6` and `4acb272`: latency benchmark and its recorded run;
- `b134e3d`: docs.

CI is green on `b134e3d`, including the new live Redis and Postgres job.

## What was built and why

The newsroom finally runs end to end. A reporter's draft comes in at the front desk. The red pen underlines claims. A runner fetches archive copies of pasted links. The fact-checker reads every page against every claim, page by page. The archivist writes a card for each page. The editor-in-chief writes a memo with a headline number, verdicts, the weakest pages and a to-do list. The memo is filed, and the reporter gets a reference number.

```mermaid
flowchart LR
    C[Client] -->|POST /check| API["API<br/>rate limit · fetch · 2 slots"]
    API --> P["Checker.check"]
    P --> X[claims]
    X --> V["verify claim × source<br/>(cache)"]
    V --> R["CheckReport<br/>summary · claims · sources ·<br/>weakest · fixes · meta · disclaimers"]
    API --> RD[("Redis<br/>cache · limits · spend")]
    API --> PG[("Postgres<br/>saved checks, 30 days")]
    R --> C
```

| Piece | What it does |
|---|---|
| `groundcheck/pipeline.py` | `Checker.check(answer, inputs)`: extract, cap at 15 claims, verify each claim against each readable source once, aggregate, credibility with agreement, summary, weakest sources, fixes |
| `groundcheck/report.py` | Frozen report models; grounding and citation disclaimers |
| `groundcheck/verifiers/cache.py` | `CachingVerifier` with versioned SHA-256 keys; in-memory LRU; never caches degraded results; a cache failure never fails a check |
| `groundcheck/fetch.py` | Polite fetcher: robots.txt, public hosts only (SSRF), safe redirects, 10 s, 2 MB, html or plain text only, 2 s per host |
| `api/main.py` | `/health`, `/ready`, `POST /check`, `GET /checks/{id}`; rate limit, concurrency cap with 503, daily budget, paid path only when allowed |
| `api/backends.py` | Redis cache, rate limit and spend ledger; Postgres store (JSONB, uuid ids, 30-day retention); in-memory fallbacks; `/ready` says which is in use |
| `api/schemas.py` | Request limits: answer ≤ 5,000 characters, 1–5 sources, ≤ 50,000 characters each |
| `bench/api_latency.py` | Cold and warm latency on 30 real answers |
| Claims fix | A marker after a full stop now belongs to the sentence before; extractor versions bumped to 2 |
| Docs | API.md, SYSTEM_DESIGN.md, RUNBOOK.md, ADRs 0030 (report), 0031 (fetching), 0032 (backends and limits); ARCHITECTURE, EVALUATION, README updates |

## Measured results
**Latency** (`bench/results/2026-12-16_api_latency/`, in-process, real NLI, 30 RAGTruth QA answers, Intel Xeon 2.30 GHz, 4 CPUs):

| | mean | p50 | p95 | max |
|---|---|---|---|---|
| cold cache | 0.94 s | 0.81 s | 2.18 s | 2.99 s |
| warm cache | ≈0.01 s | | | |

- 5.1 claims and 15.3 verifications per request, 61.7 ms per verification.
- Model load: 1.7 s.

**Not measured yet:**
- throughput under concurrency;
- memory per process;
- real cache hit rate;
- fetch success rate and the quality of HTML-to-text;
- accuracy of the product's per-source aggregated verdict (the benchmarks measured all evidence together);
- quality of the fixes and of the weakest-source choice.

**Unchanged:** extraction dev numbers after the claims fix (0.466 / 0.511 / 0.957 / 1.000).

## Key decisions and trade-offs
- **One verification per (claim, source), reused three times** (ADR 0030). This halves model calls. Cost: a claim that needs two sources *combined* is not seen as supported, and the product verdict differs from the benchmarked one (stated in EVALUATION.md).
- **Support wins in aggregation; disagreement becomes a fix**, not a majority vote.
- **Fixes are rules over report fields**, so each is traceable. No LLM writes them.
- **Fetch only what the user pasted**, with robots.txt and an SSRF guard (ADR 0031). DNS rebinding is left to network egress rules (M9).
- **Every backend has a fallback**, and `/ready` reports it (ADR 0032).
- **Rate limiting fails open; the budget fails closed.**
- **Fixed-window rate limit**: simple and atomic in Redis; allows a 2× burst at window edges, which is accepted for a demo.
- **A semaphore of 2 with a 30 s wait, then 503**: some requests stay fast rather than all becoming slow.
- **Budget overshoot accepted**: concurrent paid requests can each overshoot by one request's spend.
- **JSONB report + a few columns; `CREATE TABLE IF NOT EXISTS`**: no migration tool until the schema first changes.
- **Privacy**: random share ids, 30-day retention, no answer text in logs.

## How to run
```bash
docker compose up -d postgres redis
uv run uvicorn api.main:app --reload
curl -s localhost:8000/ready
curl -s localhost:8000/check -H 'Content-Type: application/json' \
  -d '{"answer":"The Eiffel Tower is in Paris. [1] It was finished in 1999. [1]","sources":[{"text":"The Eiffel Tower in Paris was completed in 1889."}]}'
uv run python bench/api_latency.py
GROUNDCHECK_TEST_SERVICES=1 uv run pytest tests/test_backends.py
```
Without Redis or Postgres the API still runs (in-memory fallbacks), and `/ready` shows `degraded`.

## 10 interview questions (with answers)

1. **Walk me through a request to POST /check.**
   1. Validate the body (422 on failure).
   2. Rate-limit by client IP (429).
   3. Fetch URL-only sources in parallel, politely.
   4. Wait for one of 2 CPU slots (503 after 30 s).
   5. Extract claims, keeping at most 15.
   6. Verify each claim against each readable source through the cache.
   7. Aggregate, score credibility, and build the summary, weakest sources and fixes.
   8. Record any LLM spend.
   9. Save to Postgres and return `{id, report}`.

2. **Why verify each source separately rather than all together?**
   - Per-source results are required to judge citations: you cannot tell a wrong footnote from a right one without reading each page alone.
   - Reusing them for the verdict avoids a second pass.
   - Trade-off: claims needing two sources combined look unsupported.

3. **How does your cache avoid serving stale verdicts?**
   - The key hashes the verifier name, version, parameters, claim and evidence.
   - Any change to the model, thresholds or text produces a new key.
   - Degraded results are never cached, and entries expire after 7 days.

4. **What happens if Redis goes down?**
   - At start-up, the API falls back to in-memory versions and `/ready` reports `degraded`.
   - Mid-request, cache errors are counted and ignored.
   - A rate-limiter error allows the request (fail open).
   - A spend-ledger error is treated as "budget used up", so the free path runs (fail closed).

5. **How do you stop the URL fetcher from being abused?**
   - http(s) only.
   - Every resolved address must be public, which blocks SSRF to metadata or internal services.
   - Redirects are re-checked.
   - robots.txt is respected, with requests 2 s apart per host.
   - 10 s timeout, 2 MB cap, html or plain text only.
   - Known gap: DNS rebinding, handled by network egress rules.

6. **Why a semaphore and not just more threads?**
   - The work is CPU-bound.
   - Past the number of cores, more parallel checks only make every check slower.
   - A cap of 2 keeps the admitted requests fast, and the rest get an honest 503 with Retry-After.

7. **What are the weaknesses of your rate limiter?**
   - A fixed window allows up to 2× the limit across a minute boundary.
   - Keyed by IP, so users behind one NAT share a limit, and IPv6 users can rotate addresses.
   - `X-Forwarded-For` is trusted only behind our proxy.
   - Good enough for a demo; a token bucket keyed by API key would be the upgrade.

8. **How is the daily LLM budget enforced, and can it be exceeded?**
   - A Redis `INCRBYFLOAT` per UTC day.
   - Each paid request gets a client capped at the remaining amount, and spend is recorded in a `finally` block.
   - Concurrent requests can each overshoot by about one request's spend; with 2 slots and a small cap, that is bounded and documented.
   - Demo mode never builds a paid client.

9. **Why store the report as JSONB?**
   - The report shape will change as the product evolves, and JSONB needs no migration for that.
   - A few real columns (created_at, groundedness, n_claims, version) are kept for indexing and queries.
   - Old reports are returned exactly as stored.

10. **What did you measure about latency, and what didn't you?**
    - Measured: 0.94 s mean cold (p95 2.18 s) on 30 real answers on 4 CPUs, about 15 NLI calls per request at 62 ms each; warm about 0.01 s; model load 1.7 s.
    - Not measured: concurrency throughput, memory, real cache hit rate.

## 5 teach-back questions
1. Explain to a non-engineer why "groundedness 100%" does not mean the answer is true. Use the newspaper analogy and the disclaimer text.
2. Draw the `POST /check` sequence from memory, marking where each status code (422, 429, 503) can come from.
3. A claim is supported by source 1 and contradicted by source 2. What label, which fix, and why is it not a majority vote?
4. Why does `/health` not touch Postgres, while `/ready` does? What goes wrong if you swap them?
5. Write the cache key for a verdict on paper, and say which single change would make it collide or go stale if you removed each part.
