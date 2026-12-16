# `groundcheck/config.py`: settings from environment variables

## What this file is for

**Analogy.** The desk's house rules pinned on the wall: "today's spending limit for calling the senior editor", "are we doing a training day with prepared drafts only (demo mode)?", "where is the archive room (database)?". The rules change between the training office and the real newsroom, but the staff read them from the same wall.

**Technical version.** One `Settings` class that reads configuration from environment variables (and an optional `.env` file), validates it, and is shared by the whole process. Same code, different behaviour per environment (laptop, CI, production), with no secrets in the code. This is the "config in the environment" rule from the Twelve-Factor App methodology.

**Where it sits.** Library level, imported by the API now and by the LLM client, cache and rate limiter later.

## Concepts introduced here

### Environment variables
Key–value strings the operating system passes to a process (`GROUNDCHECK_DEMO_MODE=false uv run ...`). Hosting platforms let you set them in a dashboard, including secrets, so the secret is never in git.

### `pydantic-settings` and `BaseSettings`
Like `BaseModel`, but each field is filled from an environment variable. With `env_prefix="GROUNDCHECK_"`, the field `demo_mode` reads `GROUNDCHECK_DEMO_MODE`. Values arrive as strings and Pydantic converts them: `"false"` → `False`, `"2.5"` → `2.5`. Invalid values fail at startup, not at the first request.

### `.env` file
A local file of `KEY=value` lines, read if present. It is git-ignored; `.env.example` (committed) documents the keys with no real secrets.

### `SecretStr`
A wrapper whose `repr()` prints `'**********'`. To use the value you must call `.get_secret_value()` explicitly. If someone logs the settings object, the key does not leak.

### `Literal["dev", "test", "prod"]`
A type allowing only those exact strings. `GROUNDCHECK_ENV=production` fails validation instead of silently acting like an unknown environment.

### `@property`
A method you read like an attribute: `settings.llm_enabled`, no parentheses. Used for a value *derived* from other fields, so it can never get out of sync with them.

### `@lru_cache` as a singleton
`functools.lru_cache` memoises a function: same arguments → same stored result. A function with no arguments therefore returns the same object every time: a simple, testable singleton. Tests call `get_settings.cache_clear()` to force a fresh read after changing the environment.

## Block by block

### `model_config = SettingsConfigDict(...)`
- `env_prefix="GROUNDCHECK_"`: namespaces our variables so they cannot clash with other tools' variables (e.g. a generic `DATABASE_URL` set by a platform).
- `env_file=".env"`: also read the local file if it exists (environment variables win over the file).
- `extra="ignore"`: the opposite of the schemas' `forbid`, on purpose. A `.env` file may contain other tools' variables; refusing to start because of them would be unhelpful.

### Fields
| Field | Default | Why this default |
|---|---|---|
| `env` | `"dev"` | Local development is the common case. |
| `llm_api_key` | `None` | No key → no paid calls possible. |
| `database_url`, `redis_url` | localhost URLs | Match `docker-compose.yml` port mappings for running the API outside Docker. |
| `daily_budget_usd` | `1.0`, `gt=0` | Small cap; zero/negative would be a misconfiguration and is rejected. |
| `rate_limit_per_minute` | `10`, `gt=0` | Same reasoning. |
| `demo_mode` | `True` | **Safe default**: forgetting to configure never costs money. |

### `llm_enabled` property
`True` only if a key exists **and** demo mode is off. Every paid call (M2, M4) will check this one property, so the rule lives in one place.

### `get_settings()`
Builds `Settings()` once. Reading the environment on every request would be wasteful and could give different answers mid-request.

## Edge cases and tests (`tests/test_config.py`)
The autouse fixture `_isolated_settings` runs before every test: it changes directory to an empty temp dir (so a developer's real `.env` cannot affect results) and clears the cache. `monkeypatch.setenv` sets an environment variable for one test only and restores it afterwards.

| Case | Test |
|---|---|
| Defaults are safe (demo on, no key, LLM off) | `test_defaults_are_safe` |
| Prefixed variables are read and converted | `test_reads_prefixed_environment_variables` |
| Key never appears in `repr` | `test_api_key_is_hidden_in_repr` |
| Key + demo mode still means no LLM | `test_demo_mode_disables_llm_even_with_a_key` |
| Budget 0 rejected | `test_rejects_non_positive_budget` |
| Singleton behaviour | `test_get_settings_is_cached` |

## What would break if we removed…
- `SecretStr`: an exception traceback or debug log printing settings would expose the API key.
- `demo_mode = True` default: a deploy with a forgotten variable would start spending money.
- `env_prefix`: a platform's own `ENV` or `REDIS_URL` variable could silently override ours.
- `lru_cache`: harmless functionally, but settings would be re-parsed on every call.

## M2 change: `llm_model`
`llm_model: str = "claude-haiku-5-5"` is read from `GROUNDCHECK_LLM_MODEL` and listed in `.env.example`. It is a setting rather than a constant, so the model can be switched without a code change. `AnthropicClient` refuses any model that has no price in `llm/pricing.py`.

## M3 change: `model_dir`
`model_dir: Path = Path("models")` (env `GROUNDCHECK_MODEL_DIR`) is where the ONNX models are downloaded and cached by `huggingface_hub`.
- **Why a setting:** in Docker (M9) models must live in a known folder that can be baked into the image or mounted, so the first request does not download 300 MB.
- **Why `Path`, not `str`:** pydantic-settings converts the env string to a `Path`, so the rest of the code can use `/` joins and never parses strings.
- `models/` is git-ignored: model files are pinned by repo + revision in `groundcheck/retrieval/models.py`, not committed.
- **Analogy:** the address of the archive room where the researcher's reference books are shelved.

## M6 changes: serving settings
| Setting (env `GROUNDCHECK_…`) | Default | Why |
|---|---|---|
| `max_concurrent_checks` | 2 | Semaphore size: checks running the models at once on a 4-CPU box |
| `queue_timeout_seconds` | 30 | How long a request waits for a slot before 503 |
| `trust_proxy_headers` | False | Only trust `X-Forwarded-For` behind our own proxy, or rate limits can be dodged |
| `check_retention_days` | 30 | Saved checks older than this are deleted at start-up (privacy) |
| `cache_ttl_seconds` | 604800 (7 days) | Verdict cache expiry |
| `cors_origins` | `["http://localhost:3000"]` | Origins whose browser pages may call the API (the M7 frontend) |

`database_url` and `redis_url` existed since M0 and are now used. The demo-mode comment now says what demo mode does in M6: no paid calls, ever, whatever keys are set. `.env.example` lists every new setting, with no secrets.
