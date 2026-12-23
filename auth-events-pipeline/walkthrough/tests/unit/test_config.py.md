# `tests/unit/test_config.py`

## What this file is for
Proves that `pipeline/config.py` behaves as documented: defaults, required
secrets, number parsing, secret hiding and the BigQuery switch. These are **unit
tests**: no network, no Docker, no real environment needed, so they run in
milliseconds in CI.

**Analogy.** Before trusting the laminated instruction card, the warden tests
the printing process: print a card with only the key code and check the
defaults are right, try printing one without a key code and check the printer
refuses, and hold the card up to the light to check the key code can't be seen
from the front.

## Concepts that appear here for the first time
- **pytest**: a test runner. Any function named `test_*` in a file named
  `test_*.py` is a test. A plain `assert` statement is the check; pytest
  rewrites it to show both sides when it fails.
- **`pytest.raises(ConfigError)`**: a context manager (`with` block) that passes
  only if the code inside raises that exception. `match="..."` additionally
  checks the message with a regular expression. `as exc` gives access to the
  exception afterwards.
- **`@pytest.mark.parametrize`**: runs the same test function once per row of
  inputs. Three bad values → three separate test results, each reported on its
  own.
- **`monkeypatch`**: a pytest *fixture* (an object pytest creates and passes in
  because the test asks for it by parameter name). `monkeypatch.setenv` sets an
  environment variable **for this test only** and restores it afterwards, so
  tests don't leak state into each other.
- **`-> None`**: test functions return nothing; the annotation is there because
  mypy runs in strict mode.

## Block by block

### `SECRETS`
The smallest valid environment. Most tests start from it and override one key
with `{**SECRETS, "NAME": "value"}`: `**` unpacks the dict into a new dict
literal, and the later key wins. The original `SECRETS` is never modified, so
tests can't affect each other.

### `test_defaults_are_used_when_only_secrets_are_given`
Checks the defaults match `.env.example` and that BigQuery is off by default
(the stack must run with zero cloud setup).

### `test_every_missing_secret_is_named_in_one_error`
Passes only `WAREHOUSE_PASSWORD`. Asserts the error names both missing secrets
and does **not** name the one provided: proves the list is accurate, not just
"something is missing".

### `test_blank_secret_counts_as_missing`
`"   "` must be treated as missing. Guards the `.strip()` in the code.

### `test_overrides_are_read_and_trailing_slash_is_removed`
Checks that real values replace defaults, that `"0"` is accepted for overlap
(the boundary value) and that the URL's trailing slash is removed.

### `test_invalid_integers_are_rejected` (parametrized)
Three rows: a word, a zero page size, a negative overlap. Each must raise
`ConfigError` with the right message. Testing at the boundary (0 for page size,
-5 vs. 0 for overlap) is the classic way to catch off-by-one mistakes in
`minimum` checks.

### `test_secrets_never_appear_in_repr`
Builds settings, takes `repr()`, asserts none of the three secret values occurs
in it. If someone later adds a secret field without `repr=False`... this test
would not catch it unless the new secret is added to `SECRETS`. That is a known
limit; the rule "every secret is in `REQUIRED_SECRETS` and in `SECRETS`" is
what keeps it honest.

### `test_bigquery_needs_both_project_and_key_path`
Project only → disabled. Project and key path → enabled.

### `test_reads_process_environment_by_default`
The only test that touches the real environment, through `monkeypatch` so it
is cleaned up. Proves `load_settings()` with no argument reads `os.environ`.

## How to run
```bash
pytest tests/unit/test_config.py -v
```
Result in M0: 10 tests pass (8 functions, one of them parametrized ×3).

## M7 (added 2026-12-23)
`test_dashboard_password_is_optional_and_hidden` checks three things:
- with only the required secrets, `dashboard_db_password == ""`;
- with `DASHBOARD_DB_PASSWORD` set, it is read;
- the value is not in `repr(settings)`.
