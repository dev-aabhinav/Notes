# `bench/api_latency.py`: how long a real check takes

## What this file is for
**Analogy.** Timing the desk with a stopwatch on real drafts, once with an empty card index and once with a full one.

**Technical.** It sends 30 real AI answers (RAGTruth QA responses from our dev split, MIT licence) through `POST /check`:
- The API runs in-process with FastAPI's `TestClient`, the real NLI verifier and in-memory backends.
- Each retrieved passage is sent as its own source (up to 3), so per-source checks really run.
- Pass 1 starts with an empty cache (**cold**). Pass 2 repeats the same requests (**warm**).
- Results go to `bench/results/<date>_api_latency/` (run.json with hardware and git state, plus summary.md).

## What it measures, and what it does not
- **Measures**: model + pipeline + JSON time per request, the claims and verifications per request, and the model load time.
- **Does not measure**: network time, concurrency (several requests at once), memory, URL fetching, the paid path. SYSTEM_DESIGN.md marks concurrency throughput and memory as "not measured yet".

## Results (2026-12-16, Intel Xeon 2.30 GHz, 4 CPUs)
| | mean | p50 | p95 | max |
|---|---|---|---|---|
| cold | 0.94 s | 0.81 s | 2.18 s | 2.99 s |
| warm | ≈0.01 s | | | |

Per request: 5.1 claims and 15.3 verifications, about 61.7 ms per verification. Model load: 1.7 s (files already on disk). So the cost is almost all NLI, which is linear in claims × sources. The 15-claim / 5-source caps bound the worst case at 75 verifications, about 4.6 s at this rate (an estimate, not a measurement).

## Why these choices
- **Real answers, not synthetic ones**: latency depends on sentence count and length, so a made-up "hello world" would flatter us.
- **p50 / p95 / max, not just the mean**: users feel the slow tail.
- **Same hardware details as eval runs** (`hardware()`, `git_state()`), so a number can always be traced to a commit and a machine.

## Interview line
"About a second cold on a 4-CPU machine for a typical answer, dominated by about 15 NLI calls. The cache makes repeats essentially free. Concurrency is not measured yet, so I wouldn't quote throughput."
