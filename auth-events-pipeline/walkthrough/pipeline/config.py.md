# `pipeline/config.py`

## What this file is for
Every setting the pipeline needs (where Keycloak is, which realm, database
login, overlap minutes, page size, BigQuery on or off) is read here, **once**,
from environment variables, and packed into a read-only `Settings` object.
Every other module receives that object as a parameter instead of reading the
environment itself.

**Analogy.** Before the warden's clerk starts a shift, the warden hands over an
instruction card: "the register is in room 4, the key code is X, re-read the
last 10 minutes of the logbook each time". The card is laminated (it can't be
changed mid-shift), and the key code is written on the back so anyone glancing
at the card can't read it. If the key code is missing, the clerk refuses to start
the shift rather than discovering it at the locked door.

Technically: `load_settings()` is that briefing. `Settings` is the laminated
card (`frozen=True`). The key code on the back is `field(repr=False)`. Refusing
to start is `ConfigError` raised before any work happens.

**Where it sits in the pipeline.** Not a pipeline step; it's used by every step.
In M5 the Airflow DAG will build the environment mapping from Airflow
Connections/Variables and call `load_settings(mapping)`.

## Block by block

### Module docstring (lines 1-9)
A docstring is the string literal at the top of a module/function; Python stores
it as `__doc__` and tools show it. Here it states the two design rules: only
this module reads the environment, and secrets have no defaults.

### Imports
```python
from __future__ import annotations
```
Makes all type hints be stored as strings and evaluated lazily. In practice it
lets us write modern hints like `dict[str, str | int]` without worrying about the
Python version, and lets a class reference itself in its own hints. *Remove it:*
nothing breaks on 3.11+ for this file today; it is a habit that avoids subtle
errors in bigger files.

```python
import os
from collections.abc import Mapping
from dataclasses import dataclass, field
```
- `os.environ` is the process's environment variables, a dict-like object.
- `Mapping` is the abstract type "anything you can look up keys in, read-only".
  Both `os.environ` and a plain `dict` are Mappings, which is why tests can pass
  a dict.
- `dataclass` generates `__init__`, `__repr__` and `__eq__` from the class's
  annotated fields, so we don't write boilerplate.

### `REQUIRED_SECRETS`
```python
REQUIRED_SECRETS = ("PIPELINE_CLIENT_SECRET", "WAREHOUSE_PASSWORD", "IP_HASH_KEY")
```
A tuple (immutable list) of the settings with no default. Keeping them in one
list lets `load_settings` report **all** missing ones in one error. Without it,
you'd fix one, restart, hit the next: three restarts instead of one.

### `ConfigError`
```python
class ConfigError(ValueError):
```
Our own exception type, subclassing `ValueError` (the built-in "bad value"
error). A named type lets callers (and tests) catch exactly configuration
problems: `pytest.raises(ConfigError)`. Subclassing `ValueError` means generic
code that catches `ValueError` still works.

### `Settings`
```python
@dataclass(frozen=True)
class Settings:
```
- `@dataclass` is a **decorator**: a function that takes the class and returns
  an enhanced version (with generated `__init__` etc.).
- `frozen=True`: assigning `settings.page_size = 5` raises
  `FrozenInstanceError`. A run's configuration should not change while it runs.
  *Remove it:* any function could silently mutate shared settings and affect
  later steps; nothing would warn you.

Fields: the order matters. In a dataclass, fields **without** defaults must come
before fields **with** defaults (Python's own rule for function arguments). The
first four have no default; the rest have defaults that match `.env.example`.

```python
pipeline_client_secret: str = field(repr=False)
warehouse_password: str = field(default="", repr=False)
ip_hash_key: str = field(default="", repr=False)
```
`field(repr=False)` removes the field from the generated `__repr__`, the text
you see when printing the object or when it appears in a traceback. Airflow logs
task output, so `print(settings)` or an exception message containing the object
must never print a password. *Remove it:* the secret appears in plain text in
Airflow logs that anyone with UI access can read. A test
(`test_secrets_never_appear_in_repr`) guards this.

Why do two secret fields have `default=""` if they are required? Only because of
the dataclass ordering rule above. They're still required: `load_settings`
refuses to build `Settings` without them.

```python
@property
def bigquery_enabled(self) -> bool:
    return bool(self.bigquery_project and self.google_application_credentials)
```
A `@property` is a method you read like an attribute: `settings.bigquery_enabled`
(no parentheses). It's computed from the two fields, so it can never disagree
with them. Both are required because a project without a key can't
authenticate, and a key without a project doesn't know where to load. This is
the switch behind "BigQuery loading is enabled only when a service-account key
is configured".

```python
def warehouse_connect_kwargs(self) -> dict[str, str | int]:
```
Returns keyword arguments for `psycopg.connect(**kwargs)` (M4). Why not a DSN
string like `postgresql://user:pass@host/db`? A password containing `@`, `/` or
`:` would break the URL unless escaped. Passing separate arguments avoids
escaping bugs entirely.

### `_int()` helper
```python
def _int(env, name, default, minimum) -> int:
```
The leading underscore means "private to this module" by convention.
Environment variables are always strings, so numbers must be parsed.
- Empty/missing → the default.
- `int(raw)` fails on `"ten"` → `ConfigError` with the variable's name and value.
- `raise ... from None` hides the original `ValueError` traceback, so the
  message shown is the clear one, not Python's internal one.
- Value below `minimum` → `ConfigError`. Page size 0 would make the extractor
  loop forever (every page "short", zero progress) or divide by zero; catching it
  at startup is far cheaper.

### `load_settings()`
```python
def load_settings(env: Mapping[str, str] | None = None) -> Settings:
    if env is None:
        env = os.environ
```
**Dependency injection** in its simplest form: the function's input (the
environment) is a parameter with a sensible default. Tests pass a dict; Airflow
can pass a mapping built from Connections; normal use passes nothing.
*Why `None` and not `env=os.environ` as the default?* Default values are
evaluated once when the function is defined; `None` makes the lookup happen at
call time, which is clearer and safe if the environment is replaced.

```python
missing = [name for name in REQUIRED_SECRETS if not env.get(name, "").strip()]
```
A **list comprehension**: builds a list of required names whose value is
missing **or blank** (`.strip()` turns `"   "` into `""`, which is falsy).
A blank secret is as bad as a missing one: hashing IPs with an empty key would
be easy to reverse (anyone could hash every IPv4 address and match them).

Then the `Settings(...)` call: each value comes from the environment or a
default. Notes on specific lines:
- `.rstrip("/")` on the Keycloak URL, so later code can write
  `f"{url}/admin/realms/..."` without producing `//admin`.
- `EXTRACT_OVERLAP_MINUTES` allows `minimum=0`: zero overlap is allowed so a test
  can demonstrate the late-event bug the overlap prevents.
- `.strip()` on the BigQuery fields: a value of `" "` in `.env` must not
  accidentally switch BigQuery on.

## Edge cases and the tests that cover them
| Edge case | Test |
|---|---|
| Only secrets set → all defaults correct | `test_defaults_are_used_when_only_secrets_are_given` |
| Several secrets missing → one error naming all | `test_every_missing_secret_is_named_in_one_error` |
| Secret set to spaces | `test_blank_secret_counts_as_missing` |
| Trailing slash in URL, overlap 0, custom page size | `test_overrides_are_read_and_trailing_slash_is_removed` |
| Non-integer, zero page size, negative overlap | `test_invalid_integers_are_rejected` (3 cases) |
| Secrets in `repr` | `test_secrets_never_appear_in_repr` |
| BigQuery half-configured | `test_bigquery_needs_both_project_and_key_path` |
| Real environment used when no mapping is passed | `test_reads_process_environment_by_default` |

## What would break if we removed...
- **`frozen=True`**: shared settings could be mutated mid-run without warning.
- **`repr=False`**: secrets appear in logs and tracebacks.
- **The `missing` check**: the run would start, extract data, and crash at the
  database login, leaving a half-finished run; worse, an empty IP hash key would
  be accepted and produce reversible hashes.
- **`minimum` checks in `_int`**: `EXTRACT_PAGE_SIZE=0` would make paging never
  progress.
- **`.rstrip("/")`**: URLs like `http://keycloak:8080//admin/...`; some servers
  reject double slashes.

## M6: BigQuery settings (added 2026-12-23)
| Setting | Default | Why |
|---|---|---|
| `BIGQUERY_PROJECT` | empty | Empty = BigQuery off (task skipped, CLI refuses) |
| `BIGQUERY_DATASET` | `auth_events` | Names the dataset; validated before use in SQL |
| `BIGQUERY_LOCATION` | `US` | Where the dataset lives; fixed once created |
| `BIGQUERY_SYNC_LOOKBACK_DAYS` | 30 (min 1) | How many recent days are checked for changes each run |
| `BIGQUERY_MAX_BYTES_BILLED` | 100 MiB (min 10 MiB) | Hard cap per query; BigQuery refuses bigger queries instead of billing them |
| `GOOGLE_APPLICATION_CREDENTIALS` | empty | Path to the service-account key file |

- `bigquery_enabled` needs **both** a project and a key path, so half a
  configuration never tries to connect.
- Why the 10 MiB minimum: BigQuery bills at least 10 MB per query, so a lower
  cap would refuse every query.
- Tests: `tests/unit/test_bigquery_sync.py::test_bigquery_settings_defaults_and_validation`.

## M7: `dashboard_db_password` (added 2026-12-23)
```python
dashboard_db_password: str = field(default="", repr=False)
...
dashboard_db_password=env.get("DASHBOARD_DB_PASSWORD", ""),
```
- **Optional**, unlike the three required secrets. Only `migrate` uses it,
  and the pipeline runs without a dashboard. Without it, the read-only role
  exists but can't log in.
- `repr=False`, like every secret, so it never appears in a log line that
  prints the settings.

| Case | Test |
|---|---|
| Default empty; read from the environment; not in `repr` | `tests/unit/test_config.py::test_dashboard_password_is_optional_and_hidden` |
