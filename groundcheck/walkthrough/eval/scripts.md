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

## M4 scripts

### `eval/tune_nli.py`
**Analogy.** Before the fact-checker starts work, the editor-in-chief runs a trial on old cases (dev only) to decide which fact-checker to hire, whether the cheaper "compressed" version of them is good enough, and how sure they must be before signing off.

**What it does.**
1. Loads FEVER dev (1,000 claims) and RAGTruth dev (991 sentences).
2. Runs evidence selection once per claim (top-5 sentences with `bm25-rerank`) and caches it in `data/derived/nli_scores/`. Retrieval does not depend on the NLI model, so it is not repeated 12 times.
3. For each of 12 configurations (3 sizes × fp32/int8 × concat/max) scores every claim once, caching P(entailment), P(contradiction) and the model time per claim.
4. Tries 19 × 19 = 361 threshold pairs on the cached scores; keeps the best mean macro-F1.
5. Applies the selection rule (below), picks the cascade's escalation threshold, and writes `eval/configs/nli.json` and `eval/results/<date>_tuning_nli_dev/`.

**The rule was committed before any run** (commit "eval: add NLI tuning on dev with the selection rule fixed before any run"), so the choice cannot be bent to fit results:
- int8 is used unless it loses more than 0.01 mean macro-F1 vs fp32;
- the default is the best configuration, but a faster one within 0.01 of it wins;
- the cascade escalates claims below the largest confidence threshold that sends ≤ 25% of dev claims to the LLM.

**Python worth knowing.**
- `global CACHE` in `main()`: the smoke mode points the cache at a temporary folder so a 12-example trial can never pollute the real cache. `global` lets a function rebind a module-level name.
- `labels_for` is `decide()` vectorised with NumPy boolean masks: `pred[support_ok] = SUPPORTED` sets every position where the mask is True at once. 361 threshold pairs × 2,000 claims run in seconds.
- `git_state()` is recorded at the **start**, so the run names the commit whose code actually ran, even if files are edited while it runs.
- `--smoke N`: first N examples, temporary cache, nothing saved. It caught a bug before the real run: slotted dataclasses have no `__dict__`.

### `eval/run_eval.py` (M4 change)
Now builds every verifier through `groundcheck/verifiers/factory.py`, the same code the API will use. Paid verifiers (`llm_judge`, `cascade`) need an API key, demo mode off and `--max-cost-usd`; the client is wrapped in `BudgetedClient`, and if the cap is hit mid-run the folder is deleted ("no run saved"), because later claims would have silently fallen back.

## M5 scripts

### `eval/tune_citation.py`
**Analogy.** Before checking footnotes for real, the editor-in-chief decides on old cases how sure the fact-checker must be before saying "this page backs the sentence".

**What it does.** Scores AttributionBench dev (1,198 citations) once with the default NLI model (xsmall int8, concat), caches the probabilities in `data/derived/citation_scores/`, tries support thresholds 0.05–0.95 (contradiction fixed at 0.95) for binary macro-F1, and writes `eval/configs/citation.json` plus `eval/results/2026-12-16_tuning_citation_dev/`.

**Rule committed before the run:** keep the default threshold (0.05) unless another beats it by at least 0.01 macro-F1. Result: 0.05 was best (0.665), so the default stayed and the citation check uses the same verifier as claim checking. `tests/test_verifier_factory.py` checks `citation.json` against the factory.

**An honest caveat.** The best value sits at the edge of the grid (0.05 was the lowest value tried), so an even lower threshold might be better. We did not extend the grid after seeing results: that would be tuning to the data. Noted as a limitation.

**Python worth knowing.** It reuses `labels_for` and `SUPPORTED` from `tune_nli.py` (one implementation of the decision rule, vectorised).

### `eval/run_citation_eval.py`
Runs a verifier on AttributionBench, one claim with its cited text per row, and writes `eval/results/<date>_citation_<split>_<verifier>/` (run.json, predictions.jsonl, summary.md). `--confirm-test` is required for `test` and `test_ood`. `git_state()` is recorded at the start. Paid verifiers are not wired in yet (they would need the budget flags from `run_eval.py`).

### `eval/run_credibility_eval.py`
Classifies each URL of `eval/credibility/{dev,test}.jsonl` (URL only, no page fetched), and writes `eval/results/<date>_credibility_<split>/` with accuracy, coverage, precision-when-asserting, level accuracy, per-type counts and the error list. The items file's SHA-256 goes into run.json so a later edit to the labels is detectable.

### The hand-labelled credibility set (`eval/credibility/`)
- **Where the URLs come from:** real URLs written inside AttributionBench references; one per host. Dev: 70 hosts from the dev split (seed 0). Test: hosts from the test split not in dev; the first 70 (seed 1) were looked at while writing the rules and were thrown away; the 60 test items come from the other 304 (seed 2).
- **Order of work, which is the whole point:** label dev → adjust rules on dev (one rule added: date-archive URLs) → commit the rules → only then draw and label test → run test once.
- **Who labelled:** drafted during development and not yet reviewed; review them yourself before quoting the numbers. `GUIDELINES.md` defines each type; `README.md` lists weaknesses (circularity, small n, no satire in the sample, one labeller).

## M7 scripts (data for the web app)

### `eval/build_dashboard.py`
**Analogy.** The editor-in-chief's wall chart, copied line by line from the filed test reports by a clerk who is not allowed to type numbers.

**What it does.** Reads a fixed list of `run.json` files and writes `web/src/data/evaluation.json`, which the `/evaluation` page renders. The runs are:
- test splits of FEVER and RAGTruth verification;
- retrieval;
- extraction;
- citation test and test_ood;
- credibility;
- the latency benchmark.

**Choices worth defending.**
- **Test runs only.** Dev runs were used to make choices, so their scores are optimistic.
- **Every row carries its run folder, commit, date and command.** The page links each number to its evidence.
- **Deterministic output** (`sort_keys`, no timestamp). `--check` regenerates in memory and compares with the committed file. `tests/test_web_data.py` runs it, so an edited or stale file fails the build.
- **A "not measured yet" list lives in the script**, so the dashboard states what is missing (LLM judge, concurrency, labeller agreement…).
- **Verification tables include flag recall and precision**, not just macro-F1. On RAGTruth the majority class has the best accuracy (0.914) while catching nothing, and the page says so in the table description.

**Python worth knowing.** `next(RESULTS_DIR.glob(...))` takes the first match of a pattern. It raises `StopIteration` if the run is missing, so the script fails loudly rather than producing a table with holes.

### `eval/build_gallery.py`
**Analogy.** A binder of past drafts with the desk's *actual* memos clipped on, each stamped with the date and the edition of the desk that wrote it.

**What it does.** Runs the free default pipeline (`Checker(RuleBasedExtractor(), nli-xsmall)`) on:
- **3 constructed examples** (`eval/gallery/constructed.json`): satire source, wrong footnotes, contradiction plus an uncited claim. URLs use the reserved `.example` domain (RFC 2606), so no real site is imitated, and the texts are written by us.
- **4 real RAGTruth answers** (MIT licence), picked by a **fixed rule written before looking at results**: dev split, manifest order, QA only, the first 2 that annotators flagged and the first 2 they did not. That prevents cherry-picking flattering examples. Human-marked spans are kept and shown next to our verdicts.

It writes `web/src/data/examples.json` with each input, its report, and `generated` (date, commit, dirty flag, command, verifier).

**Details.**
- `meta.seconds` is set to 0 before saving. Timing varies per machine and would change the file on every rebuild; the benchmark is where timing lives.
- The test requires `dirty: false`, so the gallery must be built from committed code. That is why the scripts were committed first and the data in a second commit.

**What the gallery already showed (M8 material, written in `eval/gallery/README.md`).**
- On the satire page, the whole-page premise including "all stories on this site are fictional" gave "not enough info", even though the page contains the claim almost word for word. Given only that sentence, the verifier says "supported".
- RAGTruth 12281: meta-sentences like "Unable to answer based on given passages" are treated as factual claims.

### `api/export_openapi.py`
Writes `app.openapi()` (the schema FastAPI builds from the Pydantic models) to `web/openapi.json`, with sorted keys and a trailing newline so the same schema always gives the same bytes. It is the first link in the chain: Pydantic model → OpenAPI JSON → TypeScript types. `tests/test_web_data.py::test_openapi_file_matches_the_api` fails when it is stale.


## M8 scripts (error analysis and one targeted change)

**Desk analogy.** The editor-in-chief sorts last month's wrong calls into piles, tries two fixes on practice drafts under rules written down first, and opens the sealed pile once.

```mermaid
flowchart LR
    A["error_analysis.py"] --> B["piles + hand sample"]
    B --> C["tune_evidence.py<br/>(rule committed first)"]
    C --> D["configs/evidence.json<br/>winner: null"]
    C --> E["run_eval.py nli-xsmall-hybrid<br/>dev, then test once"]
    E --> F["compare_runs.py --metric macro_f1 …"]
```

### `eval/error_analysis.py`
- **Inputs:** RAGTruth dev and the M4 score cache (`data/derived/nli_scores/`). It reuses `tune_nli.selections` and `score_all`, so the retrieval and model outputs are exactly those that chose the default.
- **For each claim:**
  - the default label, via the real `nli.decide`;
  - the joined-premise scores;
  - the best single-passage entailment (from the "max" cache);
  - the count of passages without words.
- **Piles for "supported but missed":**
  - `single_passage_supports` (best single ≥ 0.5);
  - `junk_passages` (at least half the passages without words);
  - `other`.
- **Hand sample:** 30 random `other` claims (seed 0), labelled in `eval/error_analysis/ragtruth_dev_sample.json`. The script refuses to run if that file does not cover exactly the sampled ids, so labels cannot silently go stale. `--print-sample` shows them for labelling.
- **Result:** 424 misses = 44 single-passage + 93 junk + 287 other. Hand sample: 10 multi-passage, 5 meta-statements, 4 JSON fields, 4 judgements, 3 paraphrases, 2 questionable labels, 1 list fragment, 1 retrieval miss.

### `eval/tune_evidence.py`
- **Rule in the docstring,** committed (`9c04e2a`) before any score was computed:
  - four candidates;
  - M4's threshold grid and objective;
  - four gates: RAGTruth gain interval above 0, FEVER drop ≤ 0.01, flag F1 not lower, model time ≤ 3×;
  - a tie-break toward the smaller change.
- `paired_macro_f1` bootstraps groups and computes macro-F1(A) − macro-F1(B) on the same resample, which is more sensitive than comparing two separate intervals.
- `--tag` names a re-run folder. It was added for the second run after the batching fix; both runs are committed.
- **Writes** `configs/evidence.json` (winner `null`) and `results/<date>_tuning_evidence_dev[_tag]/`.

### `eval/compare_runs.py` (M8 change)
It now also handles label metrics (`macro_f1`, `accuracy`, `flag_f1`, `flag_precision`, `flag_recall`) by recomputing them from the `gold` and `pred` columns on each resample. "A better on N examples" counts examples where A's label is right and B's is wrong.


## M9 scripts

### `eval/smoke_check.py`

**Desk analogy.** The editor-in-chief hands the fact-checker a few old drafts whose verdicts are on file. If the answers differ, the published scorecard may no longer describe the desk.

```mermaid
flowchart LR
    R["saved dev run<br/>run.json + predictions.jsonl"] --> V["make_verifier(run's verifier)"]
    D["download only that dataset's core files<br/>(checksum-pinned)"] --> L["load_split(dev)[:40]"]
    L --> P["predict()"]
    V --> P
    P --> C{"labels agree ≥ 95%<br/>median confidence gap < 0.01"}
    C -->|yes| OK["exit 0"]
    C -->|no| F["print disagreements, exit 1"]
```

- **Refuses test runs:** CI must never read the test split.
- **Why tolerances and not exact equality:** ONNX Runtime can give slightly different floats on different CPUs (AVX2 vs AVX-512 kernels). A claim sitting exactly on a threshold could flip on GitHub's machines. A median gap of 0.01 still catches any real change, such as a different model, threshold, chunking or retrieval.
- **Local result:** 40 of 40 labels agree, median gap 0.00000, in 12 s.
- **In CI:** the `Eval smoke test` job, with the `models/` folder cached by the hash of `groundcheck/retrieval/models.py`, so a model change refreshes the cache.
