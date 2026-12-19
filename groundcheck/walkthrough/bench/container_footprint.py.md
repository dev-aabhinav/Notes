# bench/container_footprint.py (M9)

## What this file is for
It measures what the production container needs, so a hosting plan can be chosen from numbers:
- image size;
- start time to `/health` and to `/ready`;
- memory after start and peak memory;
- HTTP latency over 30 real RAGTruth answers.

**Desk analogy:** measure the desk before renting the office.

```mermaid
sequenceDiagram
    participant S as script
    participant D as Docker
    participant A as API container
    S->>D: network + redis + postgres containers
    S->>D: docker run image (timer starts)
    S->>A: poll /health, then /ready
    S->>D: docker stats (idle memory)
    par every 0.2 s
        S->>D: docker stats (sampler thread)
    and 30 requests
        S->>A: POST /check (RAGTruth QA answers)
    end
    S->>D: remove everything
    S->>S: run.json + summary.md
```

## Block by block
- `requests_from_ragtruth` is reused from `bench/api_latency.py`: the same 30 answers as the M6 latency benchmark, so the numbers can be compared.
- The API is started with real Postgres and Redis containers on a private Docker network. Production has those, and the in-memory fallbacks would hide their cost.
- **Memory:**
  - `docker stats` reports cgroup memory, which includes the page cache of the model files.
  - A thread samples it every 0.2 s while the requests run, to catch the peak.
  - If the container dies, the sampler stops quietly, and the main thread's failed request reports why.
- The `try/finally` always removes the containers and the network, even after an error.
- `--fmt: skip` marks the long `docker run` argument lists, which are easier to read one flag pair per line.

## Results (2026-12-19)

| Measure | Value |
|---|---|
| Image | 910 MB |
| `/health` | 1.11 s |
| `/ready` | 2.22 s |
| Memory after `/ready` | 665 MiB |
| Peak memory | 679 MiB |
| Latency mean / p50 / max | 0.86 / 0.73 / 2.74 s |

I checked separately that resident memory inside the container (`RssAnon` ≈ 660 MiB) matches, so it is not just page cache.

## Limits
- Sampling can miss spikes shorter than 0.2 s.
- One CPU type was used.
- Requests ran one after another, so this says nothing about concurrent load.
