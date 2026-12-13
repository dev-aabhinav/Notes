# M1 summary: evaluation harness first

Date: 2026-12-13. Repo commits `874c557` … `a54ac3d` (CI green).

## What was built and why

I built the evaluation harness before any real verifier. The project's claims are numbers, and building the measuring stick first means the numbers can't be bent to flatter whatever got built first.

| Piece | What it does |
|---|---|
| Pinned data (`sources.py`, `prepare_data.py`) | Downloads FEVER (gold-evidence version, CC BY-SA 3.0) and RAGTruth (MIT) at fixed revisions; checks SHA-256 checksums on every load. |
| Label mapping + frozen splits (`datasets/`, `splits.py`, `eval/splits/`) | FEVER: SUPPORTS/REFUTES/NEI → our labels; 1,000 dev / 2,000 test claims, stratified, deduplicated, FEVER-train leaks removed (1 / 10). RAGTruth: hallucination spans → sentence labels; 991 dev / 2,976 test sentences from 150 / 450 answers. Committed manifests freeze the exact examples. |
| Metrics (`metrics.py`) | Per-label P/R/F1, macro-F1 (headline), flag P/R, accuracy, ECE and reliability bins; checked against scikit-learn. |
| Uncertainty (`bootstrap.py`) | 95% group bootstrap (1,000 resamples, whole answers resampled together). |
| Run recorder (`runner.py`, `run_eval.py`) | Times every call; writes `run.json` (command, commit, dirty flag, hardware, metrics), `predictions.jsonl`, `summary.md`; never overwrites. Test split needs `--confirm-test`. |
| Verifier interface + baselines (`verifiers/`) | `Verifier` protocol; majority-class and word-overlap baselines (threshold 0.45 tuned on dev only). |
| Error analysis + tables (`show_errors.py`, `results_table.py`) | Real failure examples from dev; tables generated from run records. |
| Docs | `docs/EVALUATION.md` (2 diagrams), ADR 0021 (datasets/splits), ADR 0022 (metrics/CIs), README results table. |

71 tests pass; ruff, strict mypy and CI are green.

## Measured results (test split, from `eval/results/`)

| Dataset | Verifier | Macro-F1 [95% CI] | Flag recall | Accuracy |
|---|---|---|---|---|
| FEVER | majority | 0.167 [0.159, 0.174] | 0.000 | 0.334 |
| FEVER | word overlap | 0.332 [0.316, 0.350] | 0.259 | 0.432 |
| RAGTruth | majority | 0.318 [0.316, 0.320] | 0.000 | 0.914 |
| RAGTruth | word overlap | 0.333 [0.318, 0.348] | 0.514 | 0.703 |

These are the floor for M2–M4.

## Key decisions and trade-offs
1. **Two datasets with different roles:** FEVER tests the verifier on clean claim–evidence pairs; RAGTruth tests it on real AI answers. Trade-off: RAGTruth's sentence labels are noisier (meta-sentences count as "supported").
2. **Manifests in git, data not:** reproducible, small and licence-friendly. Trade-off: you must download about 130 MB before evaluating.
3. **Macro-F1 + flag P/R as headline:** the majority baseline proved accuracy misleading (0.914 on RAGTruth while catching nothing).
4. **Group bootstrap:** honest intervals for correlated sentences. Trade-off: a few seconds per run.
5. **Sampled test sets:** keep later paid LLM runs affordable. Trade-off: only 114 contradicted RAGTruth test sentences, so those intervals are wide.
6. **Process guards against leakage:** dev-only tuning, `--confirm-test`, warnings in `show_errors.py`, train-overlap filter.
7. **Library vs scripts:** logic in `groundcheck/evaluation/` (tested, typed), scripts in `eval/` (thin).

Bugs caught before recording any result: the splitter cut numbered lists; the FEVER builder leaked a file handle; the dirty-flag check counted untracked files; a blind `sed` edit damaged `pyproject.toml`. All four were fixed before the results were recorded.

## How to run

```bash
cd groundcheck
uv sync
uv run pytest                                          # 71 tests, offline
uv run python eval/prepare_data.py                     # download + verify data
uv run python eval/run_eval.py --dataset ragtruth --split dev --verifier word_overlap
uv run python eval/show_errors.py eval/results/2026-12-13_ragtruth_dev_word_overlap --n 3
uv run python eval/results_table.py --split test
```

## 10 interview questions with model answers

1. **Why did you build the evaluation harness before the verifiers?**
   So that the measuring stick is fixed before I know which method I'll prefer. The datasets, label mapping, splits and metrics were frozen and committed, with baselines run, before any real model existed. Every later method is compared on the identical data under the same rules, which stops me from choosing metrics or examples that flatter my own work.

2. **Why FEVER *and* RAGTruth?**
   They test different things. FEVER gives clean single claims with evidence, so it isolates the verifier. RAGTruth gives real LLM answers with human-marked hallucinations, which is the actual use case. A method that wins on FEVER can still fail on RAGTruth, so I report both.

3. **How did you turn RAGTruth's span annotations into claim labels?**
   I split each answer into sentences and look at which annotated spans overlap each sentence: a Conflict span makes it contradicted, otherwise a Baseless span makes it not enough info, otherwise it is supported. Conflict takes precedence because it is the more serious finding. Spans annotators called "true but not in the context" still count as not enough info, because I measure support by the sources, not truth. The sentence spans are frozen in the manifest.

4. **What leakage risks did you consider?**
   Model leakage: NLI models I'll test may have been trained on FEVER train, so I removed dev/test claims whose text appears in FEVER train (11 in total). Duplication: FEVER repeats claims across rows, so I kept one row per claim. Process leakage: all tuning happens on dev; the test split requires an explicit flag and each final method is run on it once; the error-analysis script warns on test runs.

5. **Why is accuracy not your headline metric?**
   Because 91% of RAGTruth sentences are supported. I ran a majority baseline that always says "supported": 0.914 accuracy, zero problems caught. Macro-F1 averages the three labels' F1 equally, and flag recall directly measures how many unsupported claims we catch, so neither can be gamed that way.

6. **Explain precision, recall and F1 for "contradicted".**
   Precision: of the claims I called contradicted, the share that really were. Recall: of the claims that really were contradicted, the share I caught. F1 is their harmonic mean, which is low if either is low, so you can't win by being good at only one.

7. **What is calibration and why do you need it?**
   Calibration means confidence matches accuracy: claims labelled at 80% confidence should be right about 80% of the time. I measure it with ECE over 10 confidence bins. It matters because the cascade (M4) sends low-confidence claims to the LLM judge; if confidence means nothing, the expensive judge gets the wrong claims. But ECE alone isn't usefulness: my majority baseline has lower ECE on RAGTruth than word overlap.

8. **How do you compute confidence intervals, and why by group?**
   Percentile bootstrap: resample the evaluation set with replacement 1,000 times, recompute every metric, and take the 2.5th and 97.5th percentiles. I resample whole answers, not single sentences, because sentences from one answer are correlated; treating them as independent would make the intervals too narrow.

9. **How do you make sure a number in your README is real and reproducible?**
   Every run writes a folder with the command, git commit and dirty flag, hardware, the manifest checksum, model version and params, per-example predictions and all metrics. The README table is generated from those files by a script, never typed. The raw data is pinned by revision and checksum, and the exact examples are frozen in committed manifests.

10. **What did the baselines teach you?**
    Word overlap can't detect contradictions at all (F1 0 by construction). Its flag precision swings with the base rate: 0.908 on FEVER but 0.156 on RAGTruth. Error analysis showed what real verifiers must handle: one-token contradictions (October 30 vs 31), multi-hop evidence, extra qualifiers, structured data, and non-claim sentences that inflate "supported".

## 5 teach-back questions for you (answer in chat)

1. A verifier labels 200 claims "contradicted"; 150 of them really are contradicted, and the test set has 300 truly contradicted claims in total. What are its precision, recall and F1 for "contradicted"? Show the working.
2. The majority baseline scores 0.914 accuracy on RAGTruth test. Explain in your own words why that number is high, and why its macro-F1 is only about 0.32.
3. Why does the bootstrap in GroundCheck resample whole RAGTruth responses instead of individual sentences? What would go wrong with the intervals if it didn't?
4. Name the two different kinds of leakage GroundCheck guards against in M1, and the concrete mechanism used for each.
5. A verifier has an ECE of 0.02 on some dataset. Is it a good verifier? What else would you need to look at, and why?
