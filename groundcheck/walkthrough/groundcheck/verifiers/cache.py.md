# `groundcheck/verifiers/cache.py`: the verdict cache

## What this file is for
**Analogy.** The fact-checker's card index. Before re-reading a page for a sentence that has already been checked, look up the card. Cards are filed under the fact-checker's name *and edition*, so a retrained fact-checker never reuses an old card.

**Technical.** `CachingVerifier(inner, cache, ttl)` has the same interface as any `Verifier` (the decorator pattern). It looks up a key, returns the stored `VerifierResult` on a hit, and on a miss runs the inner verifier and stores the result. The storage is a two-method `Cache` protocol: Redis in production (`api/backends.py`), `MemoryCache` as the fallback and in tests (ADR 0015).

```mermaid
flowchart LR
    Q["verify(claim, evidence)"] --> K["key = sha256(json[name, version, params, claim, evidence])"]
    K --> G{"cache.get"}
    G -- hit --> H["result, cost set to 0"]
    G -- miss / error --> V["inner.verify"]
    V --> D{"degraded (fallback_reason)?"}
    D -- no --> S["cache.set(key, json, TTL)"]
    D -- yes --> X["return, do not store"]
```

## Why the key looks like that
- **Name + version + params**: changing the model, the thresholds or the evidence mode gives a new key, so stale verdicts are never served. Stale verdicts are the classic cache bug.
- **`json.dumps(..., sort_keys=True)`**: one canonical byte string for the same inputs. A naive `f"{claim}|{evidence}"` would make `("a|b", "c")` and `("a", "b|c")` collide.
- **SHA-256**: a fixed-length key (Redis keys should be short), and collisions are practically impossible.

## Rules worth defending
- **Cache failure never fails a check**: any exception in `get` or `set` is counted in `errors` and treated as "no cache".
- **Degraded results are not cached**: a verdict from a fallback (for example, the judge failed and NLI was kept) would otherwise be served for a week after the problem was fixed.
- **Cost is zeroed on a hit**: a cached verdict cost nothing this time. Otherwise `meta.cost_usd` and the daily budget would double-count.
- **TTL of 7 days** (the API reads it from the `cache_ttl_seconds` setting): long enough to help repeated checks, short enough that entries age out.

## `MemoryCache`
An LRU built on `OrderedDict`: `move_to_end` on every read and write, `popitem(last=False)` to evict the oldest. It is bounded at 10,000 items. A lock is needed because FastAPI runs `def` endpoints in a thread pool. It ignores TTL (entries leave in LRU order), which is fine for a fallback.

## Measured effect (bench/results/2026-12-16_api_latency)
On 30 real answers, a warm cache took requests from a mean of 0.94 s to about 0.01 s. That is the best case (identical requests). Real hit rates are **not measured yet**.

## Tests
- The key changes with every input.
- Hits are counted, and a broken backend (which raises) still returns verdicts.
- Degraded results are not stored.
