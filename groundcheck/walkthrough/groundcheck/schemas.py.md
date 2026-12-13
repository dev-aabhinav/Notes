# `groundcheck/schemas.py`: the standard forms of the fact-checking desk

## What this file is for

**Analogy first.** A real fact-checking desk runs on standard forms. Every underlined statement gets a slip with the same boxes: "statement", "where in the draft", "which source the reporter cited". Every page pulled from the archive gets a label: "which archive, which page, which lines". Every checker's decision goes on a signed note: "backed up / contradicted / not mentioned, how sure, which quote". Because everyone uses the same forms, you can swap one fact-checker for another without retraining the rest of the desk.

**Technical version.** This file defines the *data models* that every pipeline stage reads and writes: `Span`, `Claim`, `Source`, `Passage`, `Verdict`, and the `Label` enum. They are Pydantic models, which means each one is a class whose fields are type-checked and validated when an object is created.

**Where it sits.** At the very bottom of the architecture. Everything imports it (extraction, retrieval, verifiers, API, eval harness); it imports nothing from the project. That is deliberate: a change of verifier should never force a change in the API's response format.

```mermaid
flowchart LR
    schemas["schemas.py"] --> extract["claim extraction (M2)"]
    schemas --> retrieve["retrieval (M3)"]
    schemas --> verify["verifiers (M4)"]
    schemas --> api["api/ (M6)"]
    schemas --> eval["eval/ (M1)"]
```

## Concepts introduced here

### Pydantic `BaseModel`
In C++ you would write a struct and then a constructor that checks each field. Pydantic does the checking for you from the type hints:

```python
class Span(BaseModel):
    start: int
    end: int

Span(start=3, end=7)      # ok
Span(start="x", end=7)    # raises ValidationError: "x" is not an int
```

It also gives you JSON for free: `obj.model_dump_json()` turns an object into JSON text, and `Span.model_validate_json(text)` parses and validates JSON back into an object. FastAPI uses exactly these methods to read request bodies and write responses, which is why our pipeline types can become API types later with no extra code.

### `Field(...)` constraints
`Field(ge=0)` means "greater than or equal to 0". `Field(min_length=1)` on a string means "not empty". `Field(ge=0.0, le=1.0)` bounds a float to [0, 1]. These constraints run at construction time, so an invalid object can never exist.

### Enums and `StrEnum`
An enum is a fixed set of named values, like `enum class` in C++. `StrEnum` (Python 3.11+) makes each member *also a string*:

```python
Label.SUPPORTED == "supported"   # True
json.dumps(Label.SUPPORTED)      # '"supported"'
```

With a plain `Enum`, `json.dumps` would fail and comparisons with strings would be `False`. Since labels go into JSON files (eval results) and HTTP responses, `StrEnum` removes a whole class of serialisation bugs.

### Immutability (`frozen=True`)
Think `const` objects in C++. After creation, `claim.text = "x"` raises an error. Two reasons:
1. A claim travels through many stages; no stage should be able to change it behind another stage's back.
2. Frozen Pydantic models are **hashable** (they get a `__hash__`), so they can be dictionary keys or set members. Our cache (M6) needs keys.

### `extra="forbid"`
By default Pydantic silently ignores unknown fields. If someone writes `Claim(..., cited_sources=["s1"])` (a typo for `cited_source_ids`), the default would drop the data without an error. `forbid` turns that into a `ValidationError`.

### Validators (`@model_validator(mode="after")`)
Field constraints check one field at a time. "end must not be before start" involves two fields, so it needs a model validator. `mode="after"` means it runs after the individual fields are validated and converted, so inside it `self.start` and `self.end` are guaranteed ints.

### Half-open spans `[start, end)`
Same convention as Python slices and C++ iterators (`begin`, `end` points one past the last element). Benefits: `text[start:end]` is exactly the substring, the length is `end - start`, and an empty span is just `start == end`.

### `X | None` and tuples
`str | None` means "a string or nothing" (like `std::optional<std::string>`). `tuple[str, ...]` means "a tuple of any number of strings". We use a tuple instead of a list for `cited_source_ids` because a list is mutable (you could `.append` to it even on a frozen model) and unhashable.

## Block by block

### Module docstring (lines 1–8)
Explains the analogy in the code itself, so a reader of the repo gets the idea without these notes.

### Imports
```python
from enum import StrEnum
from pydantic import BaseModel, ConfigDict, Field, model_validator
```
Only the standard library and Pydantic. No project imports: this file is the root of the dependency tree.

### `class Label(StrEnum)`
Three members with lowercase string values. The values (not the Python names) are what appear in JSON. The order (supported, contradicted, not_enough_info) is tested, because confusion matrices in M1 will use this order.

### `class _Frozen(BaseModel)`
```python
model_config = ConfigDict(frozen=True, extra="forbid")
```
A private base class (leading underscore = "internal, do not import"). Every model inherits it, so the two rules are written once. **If removed:** each model would need its own config, and forgetting it on one model would silently make that one mutable.

### `class Span(_Frozen)`
- `start: int = Field(ge=0)` and `end: int = Field(ge=0)`: negative offsets are bugs, rejected.
- `_end_not_before_start`: raises `ValueError` if `end < start`. Pydantic converts that into a `ValidationError` for the caller. **If removed:** `Span(start=5, end=2).slice(text)` would return `""` silently, and the UI would highlight nothing with no error anywhere.
- `slice(self, text)`: returns `text[self.start : self.end]`. Small, but it gives one obvious way to get the substring and makes call sites read well.

### `class Claim(_Frozen)`
- `id`: stable identifier used to join verdicts back to claims.
- `text`: the claim itself, non-empty.
- `source_span`: where the claim came from in the answer. The comment explains the key design point: an LLM may *rewrite* a claim ("Paris has 2.1 million people" out of a longer sentence), so the text may not appear verbatim in the answer, but the span always points at the real sentence. The UI highlights the span, not the text.
- `cited_source_ids`: which sources the answer cited for this sentence (`[1]`, `[2]`). Empty tuple = uncited. Needed for the citation check in M5.

### `class Source(_Frozen)`
A document: id, full text, optional URL and title. Optional because a user can paste plain text with no URL.

### `class Passage(_Frozen)`
A chunk of a source. `source_id` links back to the `Source`; `span` locates the chunk inside the source text, so we can show "this quote, from this part of this page". `text` is non-empty: an empty passage can never support anything and would only waste model calls.

### `class Verdict(_Frozen)`
- `label` and `confidence` in [0, 1]. The comment introduces *calibration*: if a verifier says 0.8 for many claims, about 80% of them should be right. We measure that in M1.
- `evidence_passage_id` / `evidence_quote`: optional, because a "not enough info" verdict has no supporting quote. They are what make each judgment *explainable*: a human can read the quote and disagree.
- `verifier`: which component produced it ("nli", "llm_judge", "cascade"). Needed to compare verifiers in the eval harness and to include in cache keys.

## Edge cases and the tests that cover them (`tests/test_schemas.py`)
| Edge case | Test |
|---|---|
| Label strings are exactly what files/API use | `test_label_values_are_plain_strings` |
| Slicing returns the right substring | `test_span_slices_text` |
| Empty span is legal | `test_empty_span_is_allowed` |
| end < start rejected | `test_span_rejects_end_before_start` |
| Negative offset rejected | `test_span_rejects_negative_offsets` |
| Claims cannot be mutated, but can be hashed | `test_claim_is_immutable_and_hashable` |
| Misspelt field rejected | `test_claim_rejects_unknown_fields` |
| Empty claim text rejected | `test_claim_rejects_empty_text` |
| Confidence outside [0, 1] rejected (both sides) | `test_verdict_confidence_must_be_a_probability` |
| JSON round trip loses nothing | `test_verdict_round_trips_through_json` |

## What would break if we removed…
- `frozen=True`: claims become unhashable, so the M6 cache cannot use them as keys; and any stage could mutate shared objects.
- `extra="forbid"`: typos in field names silently drop data.
- The span validator: impossible spans flow to the UI and highlight nothing.
- `ge=0.0, le=1.0` on confidence: a buggy verifier returning 1.3 would corrupt calibration charts instead of failing loudly.
