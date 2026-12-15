# `groundcheck/verifiers/cascade.py`: cheap first, expensive only when unsure

## What this file is for
**Analogy.** The fact-checker signs off on clear cases. Doubtful ones go to the senior editor. If the editor cannot be reached (no petty cash left, phone line down), the fact-checker's verdict stands and the slip records why.

**Technical.** `CascadeVerifier(first, second, escalate_below)`: run `first` (NLI). If its confidence ≥ `escalate_below`, return it. Otherwise run `second` (LLM judge). If the judge failed (`fallback_reason` set), return the NLI verdict with the judge's cost added and the reason recorded; else return the judge's verdict with both costs added.

```mermaid
flowchart LR
    C[claim + evidence] --> N["NLI verifier<br/>free, ~0.1-0.3 s"]
    N --> Q{"confidence ≥<br/>escalate_below?"}
    Q -- yes --> V1[NLI verdict]
    Q -- no --> J["LLM judge<br/>paid"]
    J --> F{"judge failed?"}
    F -- no --> V2["judge verdict<br/>cost = both"]
    F -- yes --> V3["NLI verdict<br/>+ fallback_reason"]
```

## Why confidence is the switch
If confidence is calibrated, "60% sure" claims are wrong about 40% of the time, so they are where a second opinion pays off. That is why ECE (calibration error) is reported for every verifier. The threshold was chosen on dev by a rule fixed in advance: the largest value that escalates at most 25% of claims (see `eval/tune_nli.py`, ADR 0027).

## What is and is not measured
- **Measured (dev):** how many claims would be escalated at each threshold, and how accurate NLI is on the claims it keeps vs the ones it would pass on.
- **Not measured yet:** whether the judge is right on the escalated claims, and the cost per 1,000 claims. Both need paid calls, which need your approval (ADR 0013).

## Design notes
- The two stages each run evidence selection. That repeats retrieval for escalated claims (about 0.1 s): simple and correct; a shared selection is an optimisation for later.
- Costs are always added, even on failure: a failed call is still billed.

## Tests
Sure claims never reach the judge; unsure claims do and costs add; a failed judge leaves the NLI verdict with the reason and the cost.
