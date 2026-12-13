# `groundcheck/claims/__init__.py`: the claim extraction package

## What this package is for
**Analogy.** The reporter's draft comes in, and someone goes through it with a red pen, underlining each separate statement that could be checked against the archive. Each underline must be:
- **one** statement;
- understandable on its own;
- pinned to the exact place in the draft.

**Technical.** Stage 1 of the pipeline: `answer text → list[Claim]`. Each claim has `text`, `source_span` (where it sits in the answer) and `cited_source_ids`.

```mermaid
flowchart LR
    A[answer] --> U[sentence_units]
    U --> R[RuleBasedExtractor]
    U --> L[LLMClaimExtractor]
    L -. on failure .-> R
    R --> C[claims]
    L --> C
```

| File | One line |
|---|---|
| `citations.py` | finds and strips `[1]`-style markers |
| `base.py` | sentence units, result type, extractor interface |
| `rule_based.py` | baseline: one claim per claim-like sentence |
| `llm_extractor.py` | the LLM rewrites sentences into atomic, self-contained claims |
| `factory.py` | chooses an extractor from settings |

Read in that order.
