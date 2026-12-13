# `groundcheck/retrieval/`: finding the evidence

## What this package is for
**Analogy.** The researcher. The reporter's statement comes in with the pile of sources the reporter used. The researcher cuts the sources into paragraphs, then pulls out the few most likely to settle the statement, best first, for the fact-checker to read.

**Technical.** Stage 3 of the pipeline: `(claims, sources) → top-k passages per claim`. The verifier (M4) only reads those top-k passages, so a sentence retrieval misses can never be used as evidence. Retrieval quality is a *ceiling* on verification quality.

```mermaid
flowchart LR
    S[sources] --> C["chunking<br/>sentences → passages"]
    C --> T["index_text<br/>title + passage"]
    Q[claims] --> R{Ranker}
    T --> R
    R --> B[BM25]
    R --> D["dense<br/>(bi-encoder)"]
    B --> H["hybrid<br/>RRF fusion"]
    D --> H
    H --> X["cross-encoder<br/>re-rank top 20"]
    X --> K[top-k passages]
```

| File | One line |
|---|---|
| `chunking.py` | sources → sentence passages with exact spans |
| `base.py` | `Hit`, the `Ranker` protocol, `retrieve()`, `top_k()` |
| `bm25.py` | keyword ranking |
| `models.py` | pinned ONNX models: bi-encoder and cross-encoder |
| `dense.py` | embedding ranking with NumPy |
| `hybrid.py` | Reciprocal Rank Fusion |
| `rerank.py` | two-stage ranking with a cross-encoder |

Read in that order.
