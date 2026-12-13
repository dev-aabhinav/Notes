# `groundcheck/llm/anthropic_client.py`: the real client

## What this file is for
**Analogy.** The front office's phone line to one specific consultancy. It asks for the answer in a fixed format (a JSON form). It checks whether the consultant refused, ran out of paper, or sent something that is not the form. It always writes down the bill before it looks at the answer.

**Technical.** This class implements `LLMClient` with the official `anthropic` Python SDK and **structured outputs**: a JSON schema in `output_config.format` makes the API's text output conform to that schema.

## Block by block

### Imports and constants
- `MessageParam` and `OutputConfigParam` are the SDK's `TypedDict`s. Typing our request dictionaries with them lets mypy check the request shape. Without them mypy reported a `call-overload` error, because a plain `dict[str, object]` matches none of the SDK's overloads.
- `DEFAULT_MODEL = "claude-haiku-5-5"`: cheapest and fast. Extraction is a routine rewrite task (ADR 0013, still *proposed* until you approve a provider).
- `Effort = Literal[...]`: the only values the API accepts, so a typo such as `"lo"` is a type error.

### `__init__`
- `cost_usd(model, 0, 0)` runs first. It does nothing useful except **fail at start-up** if the model has no price. A misconfigured model is caught when the server boots, not halfway through a user's request.
- `effort="low"`: effort controls how much the model reasons before answering, which drives output tokens and therefore cost. Rewriting sentences into claims does not need deep reasoning.
- `anthropic.Anthropic(api_key=..., timeout=...)`: the SDK retries rate-limit (429) and server (5xx) errors twice by default with backoff, so we do not write our own retry loop.

### `complete_json`
1. Build `messages` (one user turn) and `output_config` (effort plus JSON-schema format).
2. Call `messages.create`. Any `anthropic.APIError`, the SDK's base error class covering connection errors, timeouts and HTTP errors, is re-raised as our `LLMError`. `from error` keeps the original traceback for debugging.
3. **Bill first:** compute the cost from `response.usage` *before* any check, so every later failure carries it.
4. Check `stop_reason`:
   - `"refusal"`: the model declined; there is no usable output.
   - `"max_tokens"`: output was cut off. JSON cut mid-way is invalid, so fail clearly instead of with a confusing parse error.
5. Take the first text block (`next(..., None)` returns `None` instead of raising if there is none).
6. `json.loads` it, and insist on a JSON *object* (a dict), because our callers read keys.
7. Return an `LLMResponse` with real token counts and cost.

**Why still validate when the API guarantees the schema?** Defence in depth. The guarantee covers the *shape*, not the *meaning*: the model can return sentence number 99 for a 5-sentence answer. Callers validate meaning.

## Tests (`tests/test_llm.py`)
The SDK client is replaced with a fake object, so the tests never reach the network:
- the success path checks the request we built (model, schema, effort) and the computed cost;
- a parametrized test covers refusal, max_tokens, no text block, invalid JSON and a non-object, and asserts the cost is still reported;
- an API error becomes `LLMError`;
- an unknown model fails at construction.

## Interview angle
"What can go wrong with LLM JSON output, and how do you handle it?" Network errors, refusals, truncation and wrong meaning. Each maps to `LLMError` with the cost attached, and the caller falls back to the rule-based path, so a check always completes.
