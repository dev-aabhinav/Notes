# `groundcheck/retrieval/hybrid.py`: Reciprocal Rank Fusion

## What this file is for
**Analogy.** Two researchers each hand in a ranked shortlist: the keyword scanner and the meaning-map one. The desk merges them by giving each strip points for *where* it appears on each list (1st place is worth most), and adds the points up. A strip both researchers rank highly wins.

**Technical.** RRF score(d) = Σ over rankers r: 1 / (rrf_k + rank_r(d)), with rrf_k = 60 (Cormack, Clarke & Büttcher, 2009). Only each ranker's top `depth` (50) count.

## Why ranks, not scores?
BM25 scores are unbounded (5.2, 17.8, …), and cosine similarities lie between −1 and 1. Adding them would need a scaling choice that is fragile and must be tuned. Ranks are always comparable. The constant 60 flattens the difference between rank 1 and rank 2, so one ranker's top pick cannot dominate alone. It is the paper's value and is **not tuned** here, so there is nothing to overfit.

## Worked example (from `test_rrf_fusion_arithmetic`)
Ranker A orders the docs 0, 1, 2; ranker B orders them 2, 0, 1.

| Doc | A's term | B's term | Total |
|---|---|---|---|
| doc 0 | 1/61 | 1/62 | 0.03252 |
| doc 2 | 1/63 | 1/61 | 0.03227 |
| doc 1 | 1/62 | 1/63 | 0.03200 |

The fused order is 0, 2, 1.

## Block by block
- `rank()` runs every ranker with `k=depth`, accumulates `fused[index] += 1/(rrf_k + rank)`, and sorts by `(-score, index)` for deterministic ties.
- `params()` records the inner rankers' params too, so the run record shows the whole tree.
