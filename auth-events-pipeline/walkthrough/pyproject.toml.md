# `pyproject.toml`

## What this file is for
The single configuration file for the Python project: package metadata,
dependencies, and settings for pytest, ruff and mypy. Python packaging tools
(pip, setuptools) read it to install the project.

**Analogy.** The hostel's admin binder: the hostel's name, which suppliers we
use, and the rules every inspector follows when checking rooms.

## Block by block

### `[build-system]`
```toml
requires = ["setuptools>=75"]
build-backend = "setuptools.build_meta"
```
Tells pip which tool builds the package. `pip install -e .` uses setuptools to
create an **editable install**: Python imports `pipeline` straight from the repo
folder, so code changes take effect without reinstalling. That's how tests can
`import pipeline.config`.

### `[project]`
- `name`, `version`, `description`, `license = "MIT"`, `authors`: metadata.
- `requires-python = ">=3.11"`: pip refuses to install on older Python. 3.11 is
  the brief's floor and pandas 3.x's minimum (ADR 0004).
- `dependencies = []`: empty on purpose in M0. Each library is added in the
  milestone that first uses it, so every dependency has a reason I can explain.
  **Airflow is never listed here**: it's installed only in the Airflow image
  with Airflow's official constraints file. Keeping it out makes `pipeline/`
  installable and testable without Airflow (ADR 0001). *If we added it:* CI
  would install hundreds of packages and the pipeline code could start depending
  on Airflow internals.

### `[project.optional-dependencies] dev`
```toml
dev = ["pytest==9.2.0", "ruff==0.17.8", "mypy==2.5.0"]
```
Installed with `pip install -e ".[dev]"`. **Exact pins** (`==`) mean my laptop
and CI run the same versions, so a new ruff release with a new rule can't turn
CI red overnight. Trade-off: I upgrade them deliberately.

### `[tool.setuptools.packages.find]`
`include = ["pipeline*", "simulator*"]`: only these folders become importable
packages. Without it, setuptools auto-discovery may complain about several
top-level folders (`dags`, `sql`, `deploy`...) or package things that aren't code.

### `[tool.pytest.ini_options]`
- `testpaths = ["tests"]`: where pytest looks.
- `markers`: registers the `integration` marker. With `--strict-markers`, a
  typo like `@pytest.mark.integraton` is an error instead of a silently
  unmarked test.
- `addopts = "-m 'not integration' ..."`: by default, skip tests that need the
  Docker stack, so `pytest` alone is fast and works in CI. Run them with
  `pytest -m integration`.

### `[tool.ruff]`
Ruff is a linter (finds bugs and style problems) and formatter (rewrites code
layout consistently).
- `line-length = 100`.
- `target-version = "py311"`: only suggest syntax that works on 3.11.
- `select`: rule families. `F` (pyflakes) catches real bugs like unused or
  undefined names; `B` (bugbear) catches classic traps like mutable default
  arguments; `UP` modernises syntax; `I` sorts imports; `SIM` simplifies.

### `[tool.mypy]`
mypy is a **static type checker**: it reads the type hints and reports
mismatches without running the code. `strict = true` turns on every check
(e.g. every function must be annotated). `packages` limits it to our code.
Why strict from day one: adding it later means fixing hundreds of errors at once.

## M6: `google-cloud-bigquery>=3.30,<4` (added 2026-12-23)
- **A runtime dependency, not an extra.** It is small and already in the
  Airflow image (3.47.1 under Airflow 3.4.1's constraints). Keeping it in
  `dependencies` means one install command, and the unit tests can build
  real config objects.
- **A range, not a pin**, like the others: the image installs the pipeline
  `--no-deps`, then `pip check` fails the build if 3.47.1 didn't satisfy
  `>=3.30,<4`. It passed (`bench/results/2026-12-23-m6-bigquery/output.txt`).
- **It is not loaded at import time for most commands.** The Airflow task and
  the CLI import `pipeline.bigquery_sync` only when BigQuery is configured.
- **Typed.** The package ships `py.typed`, so mypy checks our calls into it.
  The one google-auth call without hints has a narrow
  `# type: ignore[no-untyped-call]`.

## M8: mypy also checks `bench.m8`
`packages = ["pipeline", "simulator", "bench.m8"]`.
- The measurement scripts produce the numbers the README quotes, so they get
  the same strict type checks as the pipeline. CI's `mypy` step now covers
  them.
- **`bench.m8`, not `bench`.** Checking the whole `bench` package also
  picked up an evidence script inside `bench/results/` (M6's
  `fake_sync.py`), which failed strict mode. Evidence files must stay
  exactly as they ran, so they are not "fixed" afterwards. Checking only the
  tooling package is the honest boundary.
- `bench/__init__.py` and `bench/m8/__init__.py` (empty) make them packages,
  so `python -m bench.m8.reconcile` and mypy both find them.
