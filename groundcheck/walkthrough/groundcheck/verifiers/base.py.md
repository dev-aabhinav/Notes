# `groundcheck/verifiers/base.py` (and `verifiers/__init__.py`): the verifier interface

## What this file is for
**Analogy.** The verdict slip every checker fills in, whoever they are: the junior who counts words, the NLI fact-checker, the senior editor. Because the slip is the same, the editor-in-chief can test any of them in the same way, and the desk can swap one for another.

**Technical.** `VerifierResult` (the output) and `Verifier` (the interface: `name`, `version`, `params()`, `verify(claim, evidence)`).

## Concepts
- **`typing.Protocol` (structural typing):** a class counts as a `Verifier` if it *has* these members; it does not need to inherit from anything. mypy checks the shape where a class is used as a `Verifier`. C++ analogy: a C++20 concept, or duck typing checked at compile time. In `tests/test_word_overlap.py`, `verifier: Verifier = WordOverlapVerifier(...)` is the line mypy verifies.
- **The `...` body:** in a Protocol, method bodies are just `...` (Python's "ellipsis" literal); there is no implementation, only a signature.
- **Why `version`:** results (and, from M6, cache keys) record it. Bump it whenever behaviour changes, so outputs of different versions are never mixed.
- **Why `params()`:** the run record must say exactly which settings produced a number (e.g. `threshold: 0.45`).

## `VerifierResult` fields
`label`, `confidence` ∈ [0, 1], `evidence_index` (which evidence string the decision rests on), `quote`, `cost_usd` (0 for local models; real token cost for the LLM judge in M4). Frozen and `extra="forbid"`, like all our models.

## Relation to `Verdict` (M0)
`VerifierResult` is the library-internal answer about one claim against a list of texts. The pipeline (M4/M6) wraps it into a `Verdict` with claim and passage ids for the API.

## M4 change: three optional fields on `VerifierResult`
- `decided_by`: which verifier made the call. In a cascade it tells you whether NLI or the LLM judge decided.
- `rationale`: the judge's one-sentence reason, for the UI. NLI leaves it empty: it has no words, only probabilities.
- `fallback_reason`: set when a stage failed and a cheaper answer was used ("llm error: …", "budget … used up"). `None` means everything ran as intended.

All default to `None`, so the baselines did not change and their results stay valid.
