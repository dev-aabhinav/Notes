# `groundcheck/retrieval/base.py`: the ranker interface

## What this file is for
**Analogy.** Every researcher, however they work, hands back the same thing: a numbered shortlist of strips, best first, each with a confidence mark. The desk then looks up which page each strip came from.

**Technical.** Rankers work on **plain strings**: `rank(queries, documents, k) → list[list[Hit]]`. Knowing nothing about sources or spans keeps them small and easy to test. `retrieve()` does the bookkeeping: build index texts, call the ranker, map hit indices back to `Passage` objects.

## Block by block
- `Hit` is a frozen dataclass `(index, score)`. It was first a `NamedTuple`, but mypy rejected a field called `index` because tuples already have an `.index()` method. A small lesson in how names collide.
- `Ranker(Protocol)` requires `name`, `version`, `params()` (recorded in every run) and `rank`.
  - **Batched by request:** all claims of one answer are ranked in one call, so document statistics (BM25) and document embeddings are computed once per request, not once per claim.
- `ScoredPassage` is a `NamedTuple(passage, score)`, the output the verifier will consume.
- `retrieve(claims, sources, passages, ranker, k)`:
  - builds a `{source id: title}` map, then the index texts;
  - with no claims or no passages, returns empty lists without calling the ranker.
- `top_k(scores, k)` sorts by `(-score, position)`. The position tie-break makes results deterministic: equal scores always come out in the same order, so runs are reproducible. Python slicing clamps `k` larger than the list.

## Interview angle
"Why does your ranker take strings, not passages?" Separation of concerns. Ranking is a pure function of text. Spans, sources and titles are bookkeeping handled once in `retrieve()`. That also makes the fake rankers in the tests trivial.
