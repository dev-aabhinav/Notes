# Tests walkthrough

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

## M1 test files
Each is explained in the walkthrough of the code it tests:
| Test file | Walkthrough |
|---|---|
| `tests/test_text.py` | `groundcheck/text.py.md` |
| `tests/test_metrics.py` | `groundcheck/evaluation/metrics.py.md` |
| `tests/test_bootstrap.py` | `groundcheck/evaluation/bootstrap.py.md` |
| `tests/test_splits.py` | `groundcheck/evaluation/splits.py.md` |
| `tests/test_sources.py` | `groundcheck/evaluation/sources.py.md` |
| `tests/test_datasets.py` | `groundcheck/evaluation/datasets/fever.py.md`, `ragtruth.py.md` |
| `tests/test_word_overlap.py` | `groundcheck/verifiers/word_overlap.py.md`, `majority.py.md` |
| `tests/test_runner.py` | `groundcheck/evaluation/runner.py.md` |

New techniques in M1 tests:
- **Fixture files instead of real data:** tests write tiny JSONL files into `tmp_path` and use `monkeypatch.setattr(module, "raw_path", ...)` so loaders read them. Tests stay fast, offline and deterministic.
- **Fake verifier:** `EchoVerifier` in `test_runner.py` makes the expected metrics computable by hand.
- **Cross-checking against an independent implementation:** our metrics vs scikit-learn on random data.
- **Two real bugs caught by the M1 tests before any result was recorded:** the splitter cut numbered lists ("1." became its own sentence), and the FEVER builder left a file open (Python's `ResourceWarning`, turned into a failure by `filterwarnings = ["error"]`).
- `# type: ignore[import-untyped]` on the scikit-learn import: it ships no type information, so mypy is told to accept it, for that one import only.
