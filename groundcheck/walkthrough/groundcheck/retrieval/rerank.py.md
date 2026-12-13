# `groundcheck/retrieval/rerank.py`: two-stage retrieval

## What this file is for
**Analogy.** The fast researchers make a shortlist of 20 strips. Then the careful reader reads the statement next to each of those 20 and re-orders them. The careful reader never sees the other strips; there isn't time.

**Technical.** `first_stage.rank(..., depth)` gives the candidates. All (claim, candidate) pairs are scored by the cross-encoder in **one batched call**, then each claim's candidates are re-sorted by logit and cut to `k`.

## Why two stages?
A cross-encoder must run the transformer once *per pair*: 42 passages × N claims runs. A bi-encoder runs once per text and compares vectors. So: cheap and wide first, expensive and narrow second. Depth 20 bounds the cost per claim, and the first stage's recall@20 bounds the best possible result. That is why `hit@10`/`hit@20` of the first stage matter.

## Block by block
- `pairs` is a flat list over all claims, which gives one big efficient batch.
- `offset` walks through the flat score list to hand each claim its own slice.
- Ties are broken by index, for determinism.
- The ms-marco cross-encoder was trained on web *search queries* against passages, not on claims. Whether it helps on claim→evidence is exactly what the dev run measures (ADR 0011 said "kept only if M3 shows it improves recall@k").

## Tests
`test_rerank_only_scores_first_stage_candidates`: with depth 3 out of 4 documents, the fake scorer sees exactly 3 pairs, and the order follows the scorer, not the first stage.
