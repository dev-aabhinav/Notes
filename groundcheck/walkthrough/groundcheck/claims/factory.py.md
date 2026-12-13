# `groundcheck/claims/factory.py`: choosing an extractor

## What this file is for
**Analogy.** The desk manager checks two things before booking the paid consultant: is there an account (an API key), and is the desk in "demo, no spending" mode? If either answer is wrong for spending, the junior does the work.

**Technical.** `make_extractor(settings)` returns `LLMClaimExtractor(AnthropicClient(...))` only if `settings.llm_enabled` (a key is set *and* demo mode is off) and the key is present. Otherwise it returns `RuleBasedExtractor()`.

## Block by block
- The `if` checks `settings.llm_api_key is not None` even though `llm_enabled` implies it. mypy cannot see through the property, so the explicit check *narrows* the type from `SecretStr | None` to `SecretStr` before `.get_secret_value()`.
- `.get_secret_value()`: `SecretStr` hides the key in `repr` and logs (`'**********'`). You must ask for it explicitly, at the one place it is needed.
- **Lazy import** of `AnthropicClient` inside the `if`: the `anthropic` SDK is only loaded when it will be used. Demo deployments start faster and never touch it.
- **Safe default:** money is never spent unless *two* deliberate settings are made. This follows the project rule "ask me before anything that costs money".

## Tests
- Default settings → rule-based.
- Key set but demo mode on → rule-based.
- Key set and demo off → LLM extractor.

`Settings(_env_file=None, ...)` makes sure a local `.env` file cannot change the test.
