# `groundcheck/evaluation/datasets/__init__.py`: dataset registry

**What:** a single entry point, `load_split(dataset, split, splits_dir, raw_dir)`, plus the names of the datasets and splits and `manifest_path(...)` (`eval/splits/<dataset>_<split>.jsonl`).

**Why:** scripts (`run_eval.py`, `tune_word_overlap.py`, `show_errors.py`) should not care how each dataset is stored. They name a dataset; this module dispatches to `fever.load` or `ragtruth.load`. Adding a dataset later means one new module and one new `if` branch here.

**Line notes:**
- `DATASETS = ("fever", "ragtruth")` and `SPLITS = ("dev", "test")` are tuples (immutable) and are used as `choices=` in the command-line parsers, so a typo like `--split tset` is rejected before anything runs.
- An unknown dataset raises `ValueError` listing the valid names.
