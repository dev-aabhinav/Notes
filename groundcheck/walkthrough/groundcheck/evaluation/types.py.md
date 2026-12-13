# `groundcheck/evaluation/types.py` (and `evaluation/__init__.py`)

## What it is for
**Analogy:** the answer sheet format for the editor-in-chief's test: the question (claim + evidence), the known right answer, and later the candidate's answer with timing.

**Technical:** two frozen Pydantic models.
- `EvalExample`: `id`, `dataset`, `claim`, `evidence` (tuple of strings), gold `label`, `group` (for the group bootstrap), optional `subset` (e.g. RAGTruth task type, for breakdowns).
- `Prediction`: what the runner records per example: `gold`, `pred`, `confidence` in [0, 1], `latency_ms` ≥ 0, `cost_usd` ≥ 0, plus `group` and `subset` copied through so metrics can be computed from predictions alone.

## Design notes
- These are separate from M0's `Claim`/`Verdict`: those describe a live check (spans into an answer, passage ids). Evaluation needs different fields (gold label, group). Keeping them apart stops eval-only fields leaking into the API.
- `evidence` is a tuple: FEVER gives several sentences; RAGTruth gives one long context (retrieval over it starts in M3).
- `__init__.py` holds the module docstring with the editor-in-chief analogy.
