# `groundcheck/verifiers/llm_judge.py`: the senior editor

## What this file is for
**Analogy.** The senior editor reads the underlined sentence and the clippings, writes one of the three verdicts, names the clipping that decides it, and adds a one-line note. They understand paraphrase and multi-step reasoning that the fact-checker misses, but they are paid by the hour, so only doubtful cases reach them (cascade.py). Their note is still checked like any outside input.

**Technical.** `LLMJudgeVerifier.verify(claim, evidence)`:
1. Select the same top-5 passages as NLI (`EvidenceSelector`). No passages → "not enough info" without a call (no cost).
2. Send a system prompt with the label definitions and a user message `Claim: …` + numbered passages `[0] …`.
3. Ask for JSON `{label, passage, confidence, reason}` matching `OUTPUT_SCHEMA` (structured output, M2).
4. Validate with Pydantic; check the passage number is in range; take the **quote from our own passage text**, never from the model.

```mermaid
sequenceDiagram
    participant V as LLMJudgeVerifier
    participant S as EvidenceSelector
    participant L as LLM client (budgeted)
    V->>S: select(claim, evidence)
    S-->>V: top-5 passages
    V->>L: system prompt + "Claim: ... Passages: [0] ..."
    alt answer is valid
        L-->>V: {"label", "passage", "confidence", "reason"}
        V-->>V: quote = our passage[passage]
    else error, refusal, bad JSON, budget spent
        L-->>V: LLMError(cost)
        V-->>V: NEI, confidence 0, fallback_reason, cost kept
    end
```

## Key design choices
- **"Use only the passages, never your own knowledge."** GroundCheck checks support by the sources, not truth (the README's first line). A claim that is true in the world but absent from the sources is "not enough info", matching how RAGTruth's `implicit_true` spans are labelled.
- **Partial support is not support.** "Every part of the claim, including numbers, dates, names and qualifiers" must be backed. A claim with one unbacked detail is exactly the kind of hallucination we want flagged.
- **Passage number, not quote.** Same reason as the M2 extractor: models misquote and miscount. An out-of-range number keeps the label but drops the quote (tested).
- **`-1` for "no passage", not `null`.** A plain integer keeps the JSON schema simple for structured output; any out-of-range value means "none".
- **Confidence as words.** LLMs state numbers like "87%" without being calibrated. We ask for high / medium / low and map them to 0.9 / 0.7 / 0.5. The mapping is explicit and will be checked with ECE when the judge is run. Until then its calibration is **not measured**.
- **Failure is visible, not hidden.** Alone, a failed judge returns NEI with confidence 0 and a `fallback_reason`. In the cascade, the NLI verdict is used instead.

## What is measured
Nothing yet: running it costs money and ADR 0013 is still awaiting your approval. Unit tests use a fake client. The README and EVALUATION say "not measured yet".

## Tests (`tests/test_verifiers.py`)
Uses our passage text and the cleaned reason, exact prompt format; out-of-range passage; API error and invalid JSON are marked and billed; schema labels; no call without evidence; budget refusal.
