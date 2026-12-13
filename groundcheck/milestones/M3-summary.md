# M3 summary: retrieval

Date: 2026-12-13. Repo commits `d0f1d0a` … `610a66e`.

## What was built and why

The verifier (M4) cannot read every source for every claim. Retrieval picks, for each claim, the few sentences most likely to support or contradict it. In the newsroom: the **researcher** pulls the five most relevant clippings for each red-pen underline before the fact-checker reads them.

```mermaid
flowchart LR
    S[sources] --> CH["chunking<br/>one passage per sentence<br/>(exact spans, title for search)"]
    C[claims] --> B["BM25<br/>top 20 per claim"]
    CH --> B
    B --> X["cross-encoder<br/>re-orders the 20"]
    X --> K["top 5 passages<br/>per claim → verifier (M4)"]
    CH -. alternative .-> D["bge-small embeddings"]
    D -. RRF fusion .-> H[hybrid]
    B -. RRF fusion .-> H
    H -. alternative .-> X
```

| Piece | What it does |
|---|---|
| Chunking (`retrieval/chunking.py`) | One passage per sentence with its exact character span, so the UI can highlight it. The page title is added to the text that is *searched*, not to what is shown. |
| Ranker protocol (`retrieval/base.py`) | One method: rank all claims of an answer against all passages in one call, so indexes and embeddings are built once per request. |
| BM25 (`retrieval/bm25.py`) | Keyword search with bm25s, using the project's own tokenizer and stopwords. |
| Models (`retrieval/models.py`) | ONNX Runtime + tokenizers + huggingface_hub, no PyTorch. Every model is pinned to a commit. bge-small (CLS pooling), MiniLM (mean pooling), the ms-marco cross-encoder. |
| Dense, hybrid, re-rank | Cosine search over normalised vectors; reciprocal rank fusion (k = 60); re-ranking of the first stage's top 20. |
| Factory (`retrieval/factory.py`) | Names → rankers; the default `bm25-rerank` lives here and is used by both the evaluation and (later) the API. |
| Benchmark (`evaluation/datasets/fever_retrieval.py`, `eval/prepare_retrieval.py`) | FEVER supported/refuted claims searched against their gold Wikipedia pages plus 4 seeded random pages; full BEIR copy of the Wikipedia dump, pinned. Dev 666 queries, test 1332; none dropped. |
| Metrics (`evaluation/retrieval.py`) | hit@k (all sentences of one gold set in the top k), evidence recall@k, MRR@10, latency per request; bootstrap over claim groups. |
| Comparison (`eval/compare_runs.py`) | Paired bootstrap of the per-query difference between two runs. Tie if the interval includes 0. |
| Docs | ADRs 0024 (benchmark), 0025 (ONNX Runtime), 0026 (default); ARCHITECTURE and EVALUATION sections with diagrams; README results. |

Tests: 123 pass locally, 1 skipped (the real-model test, opt-in with `GROUNDCHECK_TEST_MODELS=1`; it passed when run). ruff and strict mypy pass.

## Measured results (from `eval/results/2026-12-13_retrieval_*`)

Hardware: Intel Xeon @ 2.30GHz, 4 logical CPUs. Latency is the mean per request (one claim).

| Ranker | Dev hit@5 | Test hit@1 | Test hit@5 | Test MRR@10 | Test latency |
|---|---|---|---|---|---|
| bm25 | 0.941 [0.923, 0.961] | 0.701 | 0.930 [0.915, 0.944] | 0.798 | 2 ms |
| dense-minilm | 0.943 [0.925, 0.961] | 0.655 | 0.938 [0.926, 0.951] | 0.777 | 219 ms |
| dense-bge | 0.962 [0.947, 0.977] | 0.665 | 0.947 [0.934, 0.959] | 0.785 | 408 ms |
| dense-bge-instruct | 0.956 [0.941, 0.972] | 0.729 | 0.955 [0.944, 0.966] | 0.827 | 402 ms |
| hybrid | 0.952 [0.935, 0.968] | 0.724 | 0.947 [0.935, 0.960] | 0.820 | 387 ms |
| **bm25-rerank (default)** | 0.976 [0.964, 0.986] | 0.806 | 0.965 [0.956, 0.974] | 0.877 | 125 ms |
| hybrid-rerank | 0.979 [0.968, 0.989] | 0.807 | 0.967 [0.957, 0.976] | 0.878 | 577 ms |

Paired hit@5 differences:
- `hybrid-rerank − bm25-rerank`: dev +0.003 [+0.000, +0.008], test +0.002 [+0.000, +0.004]. **Tied** on both.
- `bm25-rerank − bm25`: dev +0.035 [+0.018, +0.051], test +0.035 [+0.021, +0.049]. **Significant** on both.

Retrieval on real AI answers: **not measured yet** (M8 error analysis).

## Key decisions and trade-offs
- **Default = BM25 top 20 → cross-encoder → top 5** (ADR 0026). Tied with hybrid + re-rank at under a quarter of the latency. The decision rule (tie → faster wins) was written before the comparison.
- **Chosen on dev, confirmed on test.** Each ranker ran once on test after the choice; every test run recorded a clean git state.
- **ONNX Runtime, not PyTorch** (ADR 0025): small install, CPU-only, fast cold start. Cost: we depend on official ONNX exports and must check them (the published cross-encoder example matched).
- **Sentence-level passages:** exact highlights and precise evidence, but a fact split over two sentences needs both retrieved. 82 dev and 151 test queries need more than one sentence; hit@k demands all of them.
- **Benchmark honesty:** FEVER claims reuse their evidence's words, which favours BM25, and the distractors are random. Both are written as limitations, not hidden.
- **Data lesson:** the first Wikipedia dump was silently truncated (252 of 666 dev queries lost). Switching to the complete BEIR copy and checking that 100% of gold sentences were found fixed it before any number was recorded.

## How to run
```bash
uv run pytest tests/test_retrieval.py tests/test_retrieval_eval.py
uv run python eval/prepare_retrieval.py            # downloads 1.9 GB once, builds pools
uv run python eval/run_retrieval_eval.py --ranker bm25-rerank --split dev
uv run python eval/compare_runs.py eval/results/2026-12-13_retrieval_dev_hybrid-rerank eval/results/2026-12-13_retrieval_dev_bm25-rerank
uv run python eval/results_table.py --kind retrieval
GROUNDCHECK_TEST_MODELS=1 uv run pytest tests/test_retrieval.py -k real_models   # downloads ~300 MB of models
```

## Open items for you
1. Carried over from M2: review the extraction gold labels; approve or reject the LLM provider (ADR 0013) and decide about an API key.
2. Carried over: make the groundcheck repo public and this Notes repo private; confirm the commit email.
3. Disk: the 1.9 GB Wikipedia dump sits in `data/raw/` and the models in `models/` (both git-ignored). They are only on the cloud machine.

## 10 interview questions with model answers

1. **Why not just use embeddings? Everyone does.**
   I measured it. On my benchmark BM25 alone is within 2.5 points of every embedding model at hit@5 on test, at 2 ms instead of 200–400 ms. The cross-encoder on top of BM25 gave the clear gain (+3.5 points, significant on both splits). Adding embeddings under the re-ranker was a statistical tie. I also say why: FEVER claims share words with their evidence, so this benchmark flatters BM25.

2. **What is the difference between a bi-encoder and a cross-encoder?**
   A bi-encoder embeds the claim and the passage separately and compares vectors, so passages can be embedded once and searched fast. A cross-encoder reads claim and passage together, so it sees word-to-word interactions and is more accurate, but it must run once per pair. That is why it only re-orders a shortlist of 20.

3. **How does reciprocal rank fusion work and why use it?**
   Each passage gets the sum of 1 / (60 + rank) over the rankers. It uses ranks, not scores, so BM25 scores and cosine similarities, which live on different scales, never need calibrating against each other.

4. **How did you decide that two configurations were tied?**
   A paired bootstrap over the same queries: resample claim groups (so related queries move together), compute the difference in hit@5, take the 95% interval. If it includes 0, it is a tie, and the faster one wins. That rule was written before the runs. Pairing matters because both systems see the same hard queries; comparing two independent intervals would be too conservative.

5. **Why hit@5 as the headline and not recall@5?**
   The verifier needs the *whole* evidence. If a fact needs two sentences and only one is retrieved, the verifier cannot confirm it. Hit@5 counts a query only if all sentences of a gold set are in the top 5. Evidence recall@5 is reported too, as partial credit.

6. **Why ONNX Runtime instead of PyTorch?**
   The product must run on a CPU-only laptop and a small cloud box. PyTorch is over a gigabyte; ONNX Runtime is tens of megabytes and starts faster. I use the official ONNX exports pinned to commits and checked one against the published example score.

7. **How do you keep results reproducible?**
   Data pinned by revision and SHA-256, models pinned by commit, seeded distractors, frozen manifests with their own checksums, and each run records the git commit and whether the tree was dirty. All 7 test runs were clean.

8. **What went wrong while building the benchmark?**
   The first Wikipedia dump I used was truncated, so 38% of dev queries had no page. I noticed because I counted dropped queries instead of silently skipping them. I switched to the complete BEIR copy and verified every gold sentence was found by text.

9. **What is the weakness of your benchmark?**
   Lexical overlap and easy distractors. Crowd workers wrote claims while reading the page, and the 4 extra pages are random. Real AI answers paraphrase, and real sources can be near-duplicates. So I treat 0.965 as an upper bound for this setting and plan to check retrieval on real answers in error analysis.

10. **What does latency depend on, and what would you do at scale?**
    Per request: building the BM25 index over the request's passages and 20 cross-encoder pairs per claim. It grows with claims × 20. At scale I would batch pairs across claims (already done), cache by source hash, cap claims per request, and only then consider a GPU or a smaller re-ranker.

## 5 teach-back questions (answer in your own words)
1. Explain to a non-engineer why the "researcher" first makes a shortlist of 20 and only then reads carefully.
2. Why does hit@5 require *every* sentence of a gold set, and what would go wrong for the verifier if it did not?
3. Walk through RRF for one passage ranked 1st by BM25 and 4th by embeddings. What is its score?
4. Why was the default chosen on dev, and what would it mean if we had changed it after seeing test?
5. Give one kind of real AI answer where BM25 would do worse than embeddings, and how we would find out.
