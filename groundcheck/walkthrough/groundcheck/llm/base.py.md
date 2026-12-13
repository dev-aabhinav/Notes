# `groundcheck/llm/base.py`: the interface every LLM client follows

## What this file is for
**Analogy.** This is the front office's order form. Every request uses the same form: instructions, the text, the shape the answer must have, and a word limit. Every reply comes back on the same receipt: the answer, which consultant wrote it, the words in and out, and the price. A failed job also comes with a receipt, because the consultant still bills for the time.

**Technical.** Three definitions: an exception type, a response model and a `Protocol`.

## Block by block

### `class LLMError(Exception)`
- There is one exception type for *every* way a call can fail: network error, API error, refusal, output cut off, invalid JSON. Callers write one `except LLMError` and fall back. They do not need to know the SDK's dozen exception classes.
- `__init__(self, message, cost_usd=0.0)` calls `super().__init__(message)`, so `str(error)` still works, and then stores `self.cost_usd`.
- **Why the cost lives on the error:** tokens are billed even when the answer is unusable, for example JSON cut off at `max_tokens`. If failures reported $0, the budget would undercount exactly when things go wrong. This was added during M2 after spotting that gap.

### `class LLMResponse(BaseModel)`
- Frozen, `extra="forbid"`: the same pattern as `schemas.py` (see that walkthrough).
- `data: dict[str, Any]` is the parsed JSON object. It is not validated against our own models here: each caller validates against its own schema, because only the caller knows what it asked for.
- `model` is the model id the API *says* answered, which is recorded for honesty in run records.
- `input_tokens`, `output_tokens` and `cost_usd` use `Field(ge=0)`, so negative values are impossible.

### `class LLMClient(Protocol)`
- `Protocol` means *structural typing*: any class with a `model` attribute and a matching `complete_json` method counts as an `LLMClient` without inheriting from it. mypy checks the match. The fake client in the tests is a plain class, and mypy accepts it wherever an `LLMClient` is expected.
- In `complete_json(self, *, system, user, schema, max_tokens)`, the `*` makes every argument keyword-only. Calls must read `complete_json(system=..., user=...)`, so the system prompt and the user text can never be swapped by accident (both are `str`, so the type checker could not catch a swap).
- The `...` body is the Protocol convention for "signature only".

## Tests (`tests/test_llm.py`)
Every failure path raises `LLMError` with the right cost. The response model rejects negative token counts.
