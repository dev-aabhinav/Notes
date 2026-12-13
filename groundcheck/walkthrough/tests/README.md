# Tests walkthrough (M0)

The test files are explained alongside the code they test:
- `tests/test_schemas.py` → see `walkthrough/groundcheck/schemas.py.md` (edge-case table)
- `tests/test_config.py` → see `walkthrough/groundcheck/config.py.md`
- `tests/test_api_health.py` → see `walkthrough/api/main.py.md`
- `tests/__init__.py` is empty; it makes `tests` a package so test module names cannot clash with library module names.

## pytest concepts used

| Concept | Meaning | Example |
|---|---|---|
| Test function | Any `test_*` function in a `test_*.py` file; a plain `assert` is the check. pytest rewrites asserts to show both sides on failure. | `assert body["status"] == "ok"` |
| `pytest.raises(E)` | Passes only if the block raises `E`. | invalid `Span` must raise `ValidationError` |
| `@pytest.mark.parametrize` | Run one test with several inputs; each is reported separately. | confidence `-0.1` and `1.1` |
| Fixture | A function pytest runs to set up (and tear down) state, injected by argument name. | `monkeypatch`, `tmp_path` |
| `autouse=True` fixture | Runs for every test in the file without being requested. | `_isolated_settings` |
| `monkeypatch` | Temporarily change env vars, attributes or the working directory; undone after the test. | `monkeypatch.setenv(...)` |
| `tmp_path` | A fresh empty temporary directory per test. | used to dodge a real `.env` |
| `yield` in a fixture | Code before `yield` is setup, code after is teardown. | cache cleared before and after |

## Settings in `pyproject.toml`
- `testpaths = ["tests"]`: where to look.
- `addopts = "-q"`: quiet output.
- `filterwarnings = ["error"]`: any warning fails the test run. This is how we caught Starlette's deprecation of `httpx` in M0 and switched to `httpx2` immediately instead of discovering it when it broke.

## Why the type-ignore comments
Two tests deliberately do something illegal (assign to a frozen field, pass an unknown argument) to check that it fails. mypy would rightly reject that code, so those lines carry `# type: ignore[...]` with the specific error code, which keeps every other line strictly checked.
