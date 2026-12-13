# `groundcheck/retrieval/factory.py`: building rankers by name

## What this file is for
**Analogy.** The desk's staffing chart. "bm25-rerank" means: the keyword scanner makes a shortlist of 20, and the careful reader re-orders it. Both the live desk (API) and the training exercise (evaluation) read the same chart, so what was tested is exactly what runs.

**Technical.** `make_ranker(name, model_dir)` builds any of the seven configurations. The constants record the decisions:
- `DEFAULT_RANKER = "bm25-rerank"` (ADR 0026);
- `TOP_K = 5` passages per claim for the verifier, which is also why hit@5 is the headline;
- `HYBRID_ENCODER = "bge-small-en-v1.5"`, chosen on dev by hit@5;
- `RERANK_DEPTH = 20` candidates.

## Why the default is BM25 + re-ranking, not hybrid + re-ranking
- On dev, hit@5 was 0.976 vs 0.979, and the paired bootstrap difference was +0.003 [+0.000, +0.0075]. Only 2 of 666 queries differ, so by the rule declared in advance they are **tied**.
- Latency is 114 ms vs 513 ms mean per request. Skipping the bi-encoder saves about 400 ms, because every passage must be embedded before searching.
- **Risk we accept and will check:** FEVER claims share words with their evidence, which flatters BM25. Real AI answers paraphrase more, which is where embeddings help. The M8 error analysis checks this on real answers. Switching back is one setting, because hybrid + re-rank stays available.

## Block by block
- The inner `dense(model)` helper avoids repeating `DenseRanker(Encoder(...))`.
- Hybrid is only built for the names that need it, so `bm25-rerank` never loads the bge model (no download, no memory).
- Unknown names raise `ValueError` with the list of valid names.

## Test-split confirmation (after the choice)
The default was fixed on dev first. Each ranker was then run once on test (1332 queries):
- `bm25-rerank` hit@5 0.965 [0.956, 0.974], 125 ms mean per request.
- `hybrid-rerank` hit@5 0.967 [0.957, 0.976], 577 ms.
- Paired difference +0.0015 [+0.000, +0.0038]: tied again. The choice held, and nothing was changed after seeing test.
Source: `eval/results/2026-12-13_retrieval_test_*`, ADR 0026.
