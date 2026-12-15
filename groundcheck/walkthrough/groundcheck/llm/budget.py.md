# `groundcheck/llm/budget.py`: the petty-cash box

## What this file is for
**Analogy.** Calls to the outside expert are paid from a cash box. Once it is empty, nobody may phone; the desk carries on with its own staff.

**Technical.** `BudgetedClient(client, max_cost_usd)` wraps any `LLMClient`. Before each call it checks `spent >= max_cost_usd`; if so it sets `exhausted = True` and raises `BudgetExceeded`. After each call (successful or failed) it adds the call's cost to `spent`.

## Key design choices
- **`BudgetExceeded` is a subclass of `LLMError`.** The extractor, the judge and the cascade already fall back on `LLMError`, so a spent budget needs no new handling anywhere: inheritance used as "is a kind of failure".
- **Failed calls count.** `LLMError` carries the cost of a billed-but-unusable response (M2); the wrapper adds it.
- **Check before the call, so the cap can be overshot by one call.** A strict cap would need the cost *before* calling, i.e. counting tokens first. For caps of cents to dollars, one call (a fraction of a cent with the proposed model) is an acceptable overshoot; it is documented in the docstring.
- **It is itself an `LLMClient`** (same `model` attribute and `complete_json` signature), so it can be passed anywhere a client goes. This is the decorator / wrapper pattern.

## Where it is used
`eval/run_eval.py` wraps the client for `llm_judge` and `cascade` runs with `--max-cost-usd`. If the budget ran out mid-run, later claims fell back instead of being judged, so the run is invalid: the script deletes the folder and exits ("no run saved"). M6 will use the same wrapper for the API's daily budget.

## Tests
Third call refused after two cheap ones (with `exhausted` set and `spent` exact); failed calls are counted.
