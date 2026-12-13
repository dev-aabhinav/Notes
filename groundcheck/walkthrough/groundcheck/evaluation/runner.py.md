# `groundcheck/evaluation/runner.py`: running a verifier and recording the run

## What this file is for
**Analogy.** The exam invigilator: hands each question to the candidate, times each answer, marks the paper with the marking scheme, and files a complete record (who sat it, when, on which paper, under what conditions, every answer, the final marks) that can never be confused with another sitting.

**Technical.** `predict` runs a verifier over examples and times each call; `compute_metrics` turns predictions into every metric with bootstrap intervals; `record_run` writes the results folder (`run.json`, `predictions.jsonl`, `summary.md`).

## Why a run record matters (the honesty rule)
Every number in the README must come from a real run, with date, dataset, split, model versions, command, hardware and raw output. `run.json` is that record. If someone asks "where does 0.332 come from?", the answer is a folder you can open and a command you can re-run.

## Block by block
- `predict`: `time.perf_counter()` before and after each `verify` call. It is a monotonic, high-resolution clock meant for measuring durations; `time.time()` can jump if the system clock is adjusted. Latency is per claim, in milliseconds.
- `compute_metrics(predictions, n_resamples, seed)`:
  - encodes gold/pred labels and confidences as arrays;
  - `all_metrics(idx)` is a **closure**: an inner function that uses the outer function's arrays (`gold`, `pred`, `conf`). The bootstrap calls it with resampled index arrays; `gold[idx]` uses NumPy *fancy indexing* to pick (and repeat) elements;
  - it returns a flat dict like `{"macro_f1": …, "contradicted.recall": …, "flag.precision": …}` so one bootstrap pass yields intervals for all of them;
  - the result also holds the confusion matrix, reliability bins (for the M7 calibration chart), latency mean/p50/p95, cost per 1,000 claims, the bootstrap settings, and per-subset accuracy/macro-F1 (point values only, to keep runs fast).
  - `dict | dict` (Python 3.9+) merges two dicts; used to add `support` next to the intervals.
- `_git(...)`: runs `git` through `subprocess.run(..., check=True)`; returns `"unknown"` if git is missing (e.g. inside a container).
- `_is_dirty()`: `git status --porcelain --untracked-files=no` lists modified *tracked* files. If any exist, the commit hash alone does not describe the code that ran, so the run is flagged `dirty`. Untracked files are ignored on purpose: otherwise the first results folder (untracked until committed) would mark every later run dirty. I hit exactly that while building M1 and fixed it before recording results.
- `hardware()`: CPU model from `/proc/cpuinfo` on Linux, logical CPU count, OS and Python version.
- `_summary_markdown`: the human-readable table in each folder.
- `record_run(...)`: keyword-only arguments (the `*` in the signature forces callers to name each argument, which avoids mixing up `dataset` and `split`). Folder name `<date>_<dataset>_<split>_<verifier>`; if it exists, a time suffix is added, so **a result is never overwritten**.

## Tests (`tests/test_runner.py`)
A fake `EchoVerifier` predicts the label named in the claim text, so the expected metrics can be worked out by hand: accuracy 0.75, ECE 0.15 (confidence 0.9 everywhere, accuracy 0.75), cost $1 per 1,000 claims, per-subset accuracy. A second test checks the folder contents and that a second run on the same day creates a new folder.

## M2 change: `git_state()`
`git_state()` returns `{"commit": ..., "dirty": ...}`. It was split out of `record_run` so that the extraction evaluation script records the code version in exactly the same way, without importing the private helpers `_git` and `_is_dirty` (a leading underscore means "internal to this module" by convention).
