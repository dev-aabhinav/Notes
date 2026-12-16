# `groundcheck/verifiers/nli.py`: the fact-checker

## What this file is for
**Analogy.** The fact-checker reads the researcher's clippings against the underlined sentence and writes one of three verdicts. Fast and free, but they only see the clippings, and long or indirect evidence can fool them.

**Technical.** Natural language inference (NLI): given a *premise* (evidence) and a *hypothesis* (claim), a model outputs P(entailment), P(contradiction), P(neutral). Entailment maps to *supported*, contradiction to *contradicted*, and neutral to *not enough info* (ADR 0007, ADR 0012).

```mermaid
flowchart LR
    C[claim] --> S["EvidenceSelector<br/>top-5 sentences"]
    E[evidence] --> S
    S --> M{mode}
    M -- concat --> P1["one premise = passages joined<br/>1 model call"]
    M -- max --> P2["one call per passage<br/>keep max P(entail), max P(contra)"]
    P1 --> D["decide()<br/>P(entail) ≥ t_s → supported<br/>P(contra) ≥ t_c → contradicted<br/>both: larger wins<br/>else not enough info"]
    P2 --> D
    D --> V["VerifierResult<br/>label, confidence, quote"]
```

## Concepts
- **Premise / hypothesis.** The model was trained on pairs like ("A man is eating pizza", "A man eats something") → entailment. Order matters: premise first.
- **Two reading modes.** *concat* sees facts spread over sentences ("Ana opened a cafe. It is in Paris." → "Ana's cafe is in Paris") in one call. *max* reads each passage alone: it can point at the exact passage, but cannot combine two. Which is better on our data is an empirical question, so both were measured on dev.
- **Two thresholds instead of argmax.** Argmax would treat 0.34 entailment as "supported" if the other two are 0.33. Thresholds tuned on dev let us require stronger evidence before saying "supported", which matters on RAGTruth where wrong "supported" verdicts hide hallucinations.
- **`NLIScores` separate from `decide()`.** Scoring is the slow part (the model); deciding is instant arithmetic. Keeping them apart lets the tuning script score each claim once and try 361 threshold pairs on the cached scores. `decide` is a pure function (no state), so it is trivial to test.

## Block by block
- `NLIVerifier.__init__`: checks the mode and that thresholds are in (0, 1]; looks up the entailment and contradiction columns by name from `model.spec.labels`.
- `params()`: everything that changes outputs: model, repo, revision, ONNX file, mode, thresholds, ranker, top_k. Recorded in every run.json.
- `score_selected`:
  - no passages → zeros (it becomes "not enough info", no model call);
  - concat → one pair (joined passages, claim); the quote is the passage retrieval ranked first (the most relevant, honestly labelled as such, not as proof);
  - max → one pair per passage; `np.argmax` finds which passage gave the strongest entailment and the strongest contradiction.
- `decide`: builds the list of labels whose probability passed its threshold, takes the largest; otherwise NEI with confidence `1 − max(P(entail), P(contra))`.

## Edge cases
- Both thresholds passed (possible in max mode: one passage entails, another contradicts) → the stronger wins. Conflicting sources are a real case; the UI should show both one day (M5/M7 note).
- Pairs over 512 tokens: the tokenizer trims the evidence, never the claim.
- No evidence: NEI with confidence 1.0 and no model call.

## Tests (`tests/test_verifiers.py`)
Thresholds and tie-break; NEI confidence; passage pointer; concat makes exactly one call with the joined premise; max scores each passage and quotes the contradicting one; no evidence → no call; bad settings rejected; softmax stable; NLI models pinned with the right label order; opt-in real-model test on the model card's examples.

## How the settings were chosen (dev) and what they achieve (test)
`eval/tune_nli.py` tried 3 sizes × fp32/int8 × concat/max with 361 threshold pairs each, on FEVER dev and RAGTruth dev, using a rule committed before running ([ADR 0027](https://github.com/dev-aabhinav/groundcheck/blob/main/docs/adr/0027-default-verifier-and-cascade.md)).
- **int8 costs nothing measurable:** at most 0.009 mean macro-F1 lost.
- **concat beats max for every model** (by 0.03–0.05): answers combine facts from several sentences.
- **xsmall wins by the rule:** 0.531 mean dev macro-F1, within 0.01 of base (0.539) and over twice as fast.
- Thresholds: support 0.05, contradict 0.95, both at the edges of the grid.

**Test:** FEVER 0.746 [0.725, 0.764] (word overlap 0.332); RAGTruth 0.321 [0.299, 0.347] (word overlap 0.333). Latency per claim including evidence selection: 23 ms on FEVER, 184 ms on RAGTruth (most of it is the re-ranker).

## Why it fails on real AI answers (first look; M8 goes deeper)
The model gives correct RAGTruth answer sentences a median P(entailment) of only 0.059: it was trained on short, single-sentence pairs (SNLI/MNLI), and answer sentences paraphrase, summarise or restate JSON data. So the best threshold is very low, and 45% of supported test sentences are still flagged. Data-to-text answers are the worst (only 38% of supported dev sentences reach 0.05).


## M8 change: the "hybrid" reading mode

**Desk analogy.** The fact-checker used to staple the five clippings together and read them as one page. Sometimes a clipping that says the sentence almost word for word got lost in the stack. In hybrid mode the fact-checker reads the stapled page *and* each clipping on its own. A clipping that backs the sentence alone is enough to say "backed". But a "contradicted" verdict still needs the stapled page: single clippings out of context gave too many false "contradicted" calls in M4.

```mermaid
flowchart LR
    S["5 selected passages"] --> J["joined premise<br/>1 model call"]
    S --> P["each passage alone<br/>1 batched call"]
    J --> E["entailment = max(joined, best single)"]
    P --> E
    J --> C["contradiction = joined only"]
    E --> D["decide() with thresholds 0.05 / 0.95"]
    C --> D
```

**Block by block.**
- `MODES` now includes `"hybrid"`.
- In `score_selected`:
  - `top` (the passage retrieval ranked first) and `premise` (the joined text) are computed once for both concat and hybrid.
  - Hybrid makes two calls: `probabilities([(premise, claim)])` and `probabilities([(s.text, claim) for s in selected])`.
- **Why two calls and not one batch:** the model pads every input in a batch to the longest one. Batched with the long joined premise, the five short passages cost as much as five long premises. One batch measured 111 ms per claim on dev; two calls measured 98 ms, with the same predictions.
- If the best single entailment beats the joined one, the verdict quotes that passage (`entailment_at = best`). That is better for the user: the quote is the sentence that actually backs the claim. Otherwise it points at `top`, as concat does.

**Why it is not the default.** A rule committed before testing (`eval/tune_evidence.py`) capped model time at 3× the default (90 ms). Hybrid passed every quality gate and failed this one, so it ships as the opt-in `nli-xsmall-hybrid`. The cap was not changed after seeing the numbers.

**Test, run once:**
- **RAGTruth macro-F1:** 0.321 → 0.347 (paired gain +0.026 [+0.021, +0.031]).
- **RAGTruth flags:** precision 0.144 → 0.162; recall 0.798 → 0.763.
- **FEVER:** unchanged at 0.746.
- **Mean latency per claim:** 23 → 51 ms on FEVER and 184 → 285 ms on RAGTruth.

**Tests added:**
- hybrid takes the best single passage and quotes it when joining hides it (3 model inputs);
- hybrid ignores a single-passage contradiction that the joined premise does not show.
