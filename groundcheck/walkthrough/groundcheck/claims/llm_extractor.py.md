# `groundcheck/claims/llm_extractor.py`: atomic claims with an LLM

## What this file is for
**Analogy.** The senior editor gets the numbered sentence strips and rewrites them as a list of separate, self-contained statements. Each statement is tagged with the strip number it came from. The editor is never asked "at which letter does this start?": we already know where each strip is. If the editor is unavailable or hands back nonsense, the junior's underlines are used instead, and the desk notes why.

**Technical.** Build a numbered-sentence prompt, request JSON matching a schema, validate it with Pydantic, map each claim to its sentence's span, and fall back to rules on any failure.

```mermaid
sequenceDiagram
    participant E as LLMClaimExtractor
    participant C as LLMClient
    participant R as RuleBasedExtractor
    E->>E: sentence_units(answer)
    alt no sentences
        E-->>E: empty result, no call
    else
        E->>C: complete_json(system, "[0] ...\n[1] ...", schema)
        alt LLMError
            E->>R: extract(answer)
            R-->>E: claims (+ fallback_reason, cost so far)
        else JSON OK
            E->>E: validate, drop bad sentence numbers
        end
    end
```

## Block by block

### `SYSTEM_PROMPT`
- Defines a claim (anything a source could support or contradict, including attributed opinions such as "reviewers call the food fresh"), then gives five rules:
  1. **Atomic**, with a worked example.
  2. **Self-contained**: resolve pronouns *using only the answer*.
  3. **Faithful**: never add or correct facts, and keep qualifiers. This matters because a verifier must judge what the answer *said*, not an improved version.
  4. **Skip** greetings, meta-comments and unattributed opinions, *but* keep claims that follow a frame such as "Based on the passages:".
  5. Write **procedures as statements**.
- The same rules are in `eval/extraction/GUIDELINES.md`, so the gold set measures exactly this definition.

### `OUTPUT_SCHEMA`
JSON Schema for `{"claims": [{"sentence": int, "claim": str}]}`, with `additionalProperties: false`. The API's structured-output mode guarantees the reply has this *shape*.

### `_Item` and `_Output` (Pydantic)
These parse the reply into typed objects. If the shape is somehow wrong, `ValidationError` triggers the fallback. They use `extra="forbid"` like the schema.

### `format_sentences(texts)`
Builds lines like `[0] First sentence.` The model refers to sentences by these numbers.

Careful: these `[0]` labels look like citation markers, which is fine *only because* the markers were stripped from `u.text` first. That is the reason `sentence_units` strips them: the model sees one kind of bracket number, not two.

### `LLMClaimExtractor.__init__`
`max_tokens=4000` gives room for long answers. Output cut off at the limit raises `LLMError` in the client, which triggers the fallback.

### `extract(answer)`
1. **No units → no call.** An empty answer would cost money to learn nothing.
2. Call the client. **`LLMError` → fall back**, keeping `error.cost_usd`.
3. Validate the reply. **`ValidationError` → fall back**, keeping `response.cost_usd`.
4. For each item:
   - normalise whitespace;
   - **range-check `sentence`**: the schema guarantees an integer, not a *valid* one, so `7` for a 5-sentence answer is counted in `invalid` and skipped;
   - empty claims are also skipped;
   - otherwise the claim takes the unit's span and citation ids.

   Ids `c{len(claims)}` stay gap-free even when items are skipped.
5. Return the claims plus cost and the invalid count.

### `_fall_back(answer, reason, cost)`
It runs the rule-based extractor and copies the result with `fallback_reason` and the real cost. `extractor` stays `"rule_based"`, so nobody can mistake fallback output for LLM output.

## Why sentence indices instead of character offsets?
LLMs are bad at counting characters. They see tokens, not letters. If the model gave offsets, a highlight could land mid-word or on text that is not there. With indices, the worst case is a *wrong sentence*, which the range check limits. This is the key design point of ADR 0008.

## Measured
**Not measured yet.** No API key or spend has been approved. The command is ready:

```
uv run python eval/run_extraction_eval.py --extractor llm --split dev --max-cost-usd 0.05
```

## Tests (`tests/test_claims.py`, fake client)
- Spans and citations come from our units.
- The model saw numbered sentences without markers.
- Out-of-range and empty items are dropped and counted.
- `LLMError` → fallback with the cost kept.
- Malformed JSON → fallback.
- An empty answer → no call.
