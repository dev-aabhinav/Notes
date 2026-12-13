# `groundcheck/retrieval/dense.py`: embedding search

## What this file is for
**Analogy.** Put every strip and the statement on the meaning map, then pick the strips closest to the statement. This finds "adhesive" when the statement says "glue", which keyword search cannot.

**Technical.** Encode all passages (`queries=False`) and all claims (`queries=True`). Then `similarity = Q @ D.T`, a (claims × passages) matrix of cosine similarities, and `top_k` per row.

## Why no FAISS (ADR 0014)
With about 42 passages per request, exact search is one tiny matrix multiply, microseconds of work. Almost all the time is spent *encoding* the passages (running the transformer), which no index library helps with.

## Block by block
- `name = f"dense:{encoder.name}"` puts the model in every run record.
- `params()` records the repo, revision and query prefix, so the run says exactly which model ran.
- `rank()`: documents first, then queries (the test checks the `queries` flags in that order).

## Cost
Latency is dominated by encoding about 42 passages per request: on dev, mean 193 ms with MiniLM and 377 ms with bge-small on this 4-CPU machine. In the product, passages are encoded once per request and shared by all of the answer's claims, so the cost per claim is lower than on this one-claim-per-request benchmark.
