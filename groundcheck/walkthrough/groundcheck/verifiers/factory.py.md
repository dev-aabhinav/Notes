# `groundcheck/verifiers/factory.py`: the desk's staffing chart for checkers

## What this file is for
**Analogy.** The staffing chart: who checks claims, with which rules. "nli" means the xsmall fact-checker, reading the five clippings together, stamping "backed up" at 5% entailment and "contradicted" at 95%. The live desk (API) and the training exercise (evaluation) read the same chart, so what was measured is what runs.

**Technical.** `make_verifier(name, settings, llm=None)` builds any verifier by name: `majority`, `word_overlap`, `nli` (the default), `nli-xsmall`, `nli-small`, `nli-base`, `llm_judge`, `cascade`. `make_default_verifier(settings)` returns the cascade only if paid calls are allowed (key set and demo mode off), otherwise NLI alone.

## Block by block
- `NLIConfig`: a frozen dataclass with model, mode and two thresholds: exactly what tuning decides.
- `WORD_OVERLAP_THRESHOLD`, `NLI_CONFIGS`, `DEFAULT_NLI`, `ESCALATE_BELOW`: constants copied from `eval/configs/`. **A test (`test_constants_match_the_recorded_dev_tuning`) fails if they ever disagree**, so nobody can "quietly tweak" a threshold in code without re-running the tuning that justifies it.
- The evidence selector is built once and shared by NLI and the judge.
- `make_llm_client`: refuses with a clear message unless `GROUNDCHECK_LLM_API_KEY` is set and `GROUNDCHECK_DEMO_MODE=false`. The SDK is imported inside the function, so it is only loaded when used.

## Why constants plus a consistency test (not reading JSON at runtime)?
- The library (and later the Docker image) should not depend on files in `eval/`.
- Constants are visible in code review; the test ties them to the recorded evidence. Same pattern as `TOP_K` in the retrieval factory.

## Measured (test, from `eval/results/2026-12-15_*_test_nli-*`)
| Name | FEVER macro-F1 | RAGTruth macro-F1 |
|---|---|---|
| `nli-xsmall` (default) | 0.746 [0.725, 0.764] | 0.321 [0.299, 0.347] |
| `nli-small` | 0.684 [0.664, 0.706] | 0.313 [0.296, 0.333] |
| `nli-base` | 0.697 [0.676, 0.717] | 0.335 [0.317, 0.352] |
| word overlap (baseline) | 0.332 [0.316, 0.350] | 0.333 [0.318, 0.348] |

## Tests (`tests/test_verifier_factory.py`)
Constants match configs; baselines build without models; unknown names rejected; paid verifiers refuse without a key or in demo mode; (opt-in) the default is NLI in demo mode.


## M8 change
`NLI_CONFIGS` gains `"nli-xsmall-hybrid"`: the same int8 xsmall model in `hybrid` mode, with thresholds (0.05, 0.95) from `eval/results/2026-12-16_tuning_evidence_dev_rerun`. `DEFAULT_NLI` is still `"nli-xsmall"`, because no M8 candidate passed the rule fixed in advance.

`tests/test_verifier_factory.py` now checks two things:
- the M4 variants still equal `eval/configs/nli.json`;
- the hybrid thresholds equal the "hybrid" row of the run named in `eval/configs/evidence.json`, whose `winner` must be `null`.

So code and recorded tuning still cannot drift apart.
