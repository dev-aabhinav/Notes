# `eval/*.py`: the evaluation command-line scripts

All are thin: argument parsing and file paths here, logic in `groundcheck/evaluation/`. That keeps the logic importable, typed and unit-tested. Run each with `uv run python eval/<script>.py`.

## Concepts
- **`argparse`:** the standard library's command-line parser (like `yargs`/`commander` in Node). `choices=` restricts values; `action="store_true"` makes a flag a boolean; `required=True` makes an option mandatory.
- **`if __name__ == "__main__": main()`:** runs `main()` only when the file is executed as a script, not when it is imported.
- **`from common import ...`:** scripts import their sibling `common.py`. Python puts a script's own folder on the import path, so this works when running `python eval/x.py`. mypy is told about it with `mypy_path = "eval"` in `pyproject.toml`.

## `eval/common.py`
Paths (`REPO`, `RAW_DIR = data/raw`, `SPLITS_DIR`, `RESULTS_DIR`, `CONFIGS_DIR`), `SEED = 13`, split sizes (FEVER 1,000 dev / 2,000 test; RAGTruth 50 / 150 responses per task), and `command_line()`, which reconstructs the exact command (`uv run python eval/... --flags`) for the run record. `Path(__file__).resolve().parents[1]` = the repo root, wherever you run the script from. `shlex.join` quotes arguments safely for a shell.

## `eval/prepare_data.py`
1. Downloads each pinned raw file (skips verified copies) and prints "checksum verified".
2. For each split and dataset, builds the manifest **only if it does not exist** (or with `--rebuild`), writes `*.jsonl` + `*.meta.json`.
Why "only if missing": manifests define the benchmark. Rebuilding silently would change which examples are tested. I rebuilt once in M1, *before* any results existed, to apply the list-marker splitter fix.

## `eval/tune_word_overlap.py`
Loads **dev** splits only, computes each example's overlap score once (it does not depend on the threshold), then for each threshold 0.05…0.95 converts scores to labels with `np.where(scores >= t, supported, nei)` and computes macro-F1. Picks the best mean across the two datasets and writes `eval/configs/word_overlap.json` with the whole grid, the objective, the date and the command. Output in M1: threshold 0.45.

## `eval/run_eval.py`
- `--dataset`, `--split`, `--verifier` (choices enforced), `--confirm-test`, `--limit` (first N examples, for smoke tests), `--results-dir`, `--resamples`.
- **Test-split speed bump:** without `--confirm-test` on the test split it exits with an error. It cannot stop someone determined, but it makes "looking at test" a deliberate act.
- `make_verifier(name)`: reads tuned params from `eval/configs/<name>.json` if present.
- Calls `record_run`, prints `summary.md`.

## `eval/show_errors.py`
Groups a run's wrong predictions by (gold → predicted), most common first, and prints a few random (seeded) examples of each with the claim and the start of the evidence. Warns loudly on a test run: studying test errors and then changing the method is leakage.

## `eval/results_table.py`
Reads every `eval/results/*/run.json` and prints one Markdown table row per run (optionally only one split). The README and EVALUATION.md tables are pasted from this output, so **no number is typed by hand**.

## M2 scripts

### `eval/sample_extraction.py`
- It draws the 18 answers for the extraction gold set from RAGTruth's upstream *train* split, quality "good", **excluding every answer in `ragtruth_dev`**. This keeps extraction labels and verifier evaluation apart.
- It uses `sample_per_stratum` (from M1) with 6 per task, then a seeded `random.Random(13).sample` picks 2 dev answers per task.
- Without flags it writes `eval/extraction/candidates.jsonl` (git-ignored): answers, sentence spans and empty claim lists, ready for labelling.
- `--check` re-draws the sample and compares answer id, task, split, text and sentence spans with `gold.jsonl`. It exits with an error on any difference, so nobody can quietly swap an easy answer in. The claims themselves are not compared.

### `eval/run_extraction_eval.py`
- Flags: `--extractor rule_based|llm` and `--split dev|test`. `--confirm-test` is required for test, the same speed bump as `run_eval.py`.
- `make_extractor`: for `llm`, it exits unless a key is set and demo mode is off. It records `model` and `effort` in the run.
- **Budget cap:** before each answer it checks `spent >= --max-cost-usd` (default $0.05). If the cap is hit, it exits *without saving a run*. A partial run would look like a result.
- The run folder `<date>_extraction_<split>_<extractor>/` contains:
  - `run.json`: date, gold path and SHA-256, extractor, git state, command, hardware, wall time, cost, fallback count and metrics;
  - `predictions.jsonl`: per answer, which extractor really ran, the fallback reason, invalid items and claims;
  - `summary.md`.

### `eval/results_table.py --kind extraction`
It prints the extraction table from `run.json` files. The default kind skips extraction runs, because they have different metrics. Tables in the README and EVALUATION.md are pasted from this output, so no number is typed by hand.

## M3 scripts

### `eval/prepare_retrieval.py`
- It downloads the pinned BEIR FEVER corpus (1.9 GB, `RAW_FILES` group `"wiki"`, checksum-verified). `prepare_data.py` skips that group, so the M1 setup stays small.
- It builds `eval/splits/fever_retrieval_{dev,test}.jsonl` and `.meta.json`, and writes the small page files under `data/derived/` (git-ignored).
- It only builds missing manifests unless `--rebuild` is given, because rebuilding changes the benchmark.

### `eval/run_retrieval_eval.py`
- `--ranker`:
  - `bm25`;
  - `dense-minilm`, `dense-bge`, `dense-bge-instruct`;
  - `hybrid` (BM25 + bge-small, RRF);
  - `hybrid-rerank`, `bm25-rerank` (cross-encoder over the top 20).
- `--split dev|test`, with `--confirm-test` for test. `--limit N` gives a smoke test.
- `HYBRID_ENCODER = "bge-small-en-v1.5"` was chosen on dev by hit@5, the headline declared in advance. The instruction variant had a better MRR but a slightly lower hit@5; the difference is within the intervals.
- Before loading, the script checks the pages file's SHA-256 against the meta file, so a stale or edited page file cannot produce numbers.
- It writes `results/<date>_retrieval_<split>_<ranker>/`:
  - `run.json`: ranker params tree, chunk window, model revisions, git state, hardware, metrics;
  - `predictions.jsonl`: per query, the top-10 passage ids and scores, plus metrics;
  - `summary.md`.

### `eval/compare_runs.py` (M3)
**Analogy.** Two researchers worked on the *same* 666 statements. Instead of comparing their overall scores (each with its own wide margin of error), look statement by statement at where they differ, and ask whether that difference could be luck.

**Technical.** A paired bootstrap:
- `diff[i] = metric_A[i] − metric_B[i]` per example;
- resample *groups* 1,000 times and take the mean difference each time;
- the 95% percentile interval of the difference is the result.

Easy and hard queries affect both runs equally and cancel out, so this is far more sensitive than checking whether two separate intervals overlap.

**Decision rule (ADR 0026):** if the interval includes 0, the runs are tied on that metric and the cheaper one wins.

**Used in M3:**
- hybrid + re-rank vs BM25 + re-rank on dev: hit@5 difference +0.003 [+0.000, +0.0075]. Only 2 of 666 queries differ, so they are **tied**, and the 4.5× faster BM25 + re-rank becomes the default.
- BM25 + re-rank vs plain BM25: +0.035 [+0.018, +0.051]. That is significant, so re-ranking earns its cost.
