# `groundcheck/evaluation/retrieval.py`: scoring rankers

## What this file is for
**Analogy.** For each test statement, the editor checks where the deciding strip landed in the researcher's shortlist, and how long the researcher took.

**Technical.** Per query: rank, then compute `hit@k`, `evidence_recall@k` (k = 1, 3, 5, 10) and `MRR@10`. Average over queries and bootstrap over claim groups. Latency is timed per request: chunking + indexing + ranking.

## The metrics
- **Found:** a retrieved passage "finds" a gold sentence if it comes from the same page and their spans overlap. Overlap rather than equality is used because our sentence splitter and FEVER's sentence boundaries can differ slightly.
- **hit@k:** 1 if *any* gold sentence is in the top k. The **headline is hit@5**, because the verifier will read the top 5 by default. This was declared in the module docstring before any dev run and used to pick the hybrid's embedding model.
- **evidence recall@k:** the share of a query's gold sentences in the top k. It differs from hit@k only for the 12% of claims needing two or more sentences.
- **MRR@10:** mean of 1 / (rank of the first gold passage), or 0 if there is none in the top 10. It rewards putting evidence *first*.
- **Latency per request:** mean, p50 and p95, measured with `time.perf_counter()`.

## Block by block
- `found(passage, example)` returns a list of booleans, one per gold sentence.
- `query_scores(ranked, example)`:
  - `marks` is a matrix of retrieved passages × gold sentences;
  - `first` is the rank of the first passage with any mark;
  - `covered[g]` = gold sentence g appears in the top k.
- `run_ranker(examples, ranker, window)` handles one request per example. It stores the top passage ids and scores in `predictions.jsonl` for error analysis.
- `summarise(rows)` builds NumPy columns per metric, bootstraps (1,000 resamples, groups = FEVER original ids), and adds latency percentiles.

## Tests (`tests/test_retrieval_eval.py`)
- Same span on the wrong page is not found.
- MRR for a rank-3 hit is 1/3.
- Evidence recall with 2 gold sentences.
- An empty ranking scores 0.
- The summary averages and latency.
