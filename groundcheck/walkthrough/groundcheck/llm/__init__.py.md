# `groundcheck/llm/__init__.py`: the LLM package

## What this package is for
**Analogy.** The senior editor (the LLM) is an outside consultant who bills by the word. Every request goes through one front office. The front office knows the rates, records each bill, and turns away work the consultant cannot do properly.

**Technical.** The package holds three things: the `LLMClient` interface (`base.py`), a dated price table (`pricing.py`) and one real implementation for the Anthropic API (`anthropic_client.py`). Everything else in GroundCheck depends only on the interface. So:
- tests use a fake client and spend nothing;
- the claim extractor (M2) and the LLM judge (M4) share one way of calling a model;
- changing provider means writing one new class, not editing the pipeline.

The file itself holds only the package docstring.

## Interview angle
"Why not call the SDK directly where you need it?" Answer: vendor lock-in and testability. The interface is one method, `complete_json`, which is all the pipeline needs. Costs are computed in one place, so the budget cap in M6 has one place to hook into.
