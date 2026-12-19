# `.github/workflows/ci.yml`

## What this file is for
**Continuous integration (CI)**: on every push to `main` (and every pull
request), GitHub starts a fresh Ubuntu machine, installs the project and runs
the same checks I run locally. If any step fails the run is red.

**Analogy.** A hostel inspector who checks every new page of the register the
moment it's added, using the same checklist every time, and flags the page
before anyone copies from it.

## Concepts
- **Workflow**: a YAML file in `.github/workflows/`. **Job**: a group of steps on
  one machine. **Step**: one command (`run:`) or a reusable **action** (`uses:`).
- **Action**: a published, versioned building block, like `actions/checkout@v7`
  (fetch the repo's code). `@v7` is the major version; current majors were
  checked in each action's README when this was written.

## Block by block
- `on: push: branches: [main]` and `pull_request:`: when the workflow runs.
- `permissions: contents: read`: the job's GitHub token may only read the code.
  If a compromised dependency ran during CI, it couldn't push or change the repo.
  Least privilege.
- `concurrency` with `cancel-in-progress: true`: two quick pushes → the first
  run is cancelled. Only the latest commit's result matters; saves CI minutes.
- `runs-on: ubuntu-24.04`: a pinned OS image instead of `ubuntu-latest`, so the
  environment doesn't change under us when GitHub moves "latest".
- `timeout-minutes: 15`: a hung step can't burn hours.
- `actions/setup-python@v7` with `python-version: "3.12"` (same as the Airflow
  image, ADR 0004) and `cache: pip`: downloaded wheels are cached between runs,
  keyed on the dependency files.
- Steps, in order of cheapest to most expensive so failures show up fast:
  1. `pip install -e ".[dev]"`
  2. `ruff check .`: lint
  3. `ruff format --check .`: fail if any file isn't formatted (doesn't
     change files)
  4. `mypy`: strict type check
  5. `pytest -v`: unit tests (integration tests are excluded by `addopts`)
- A comment marks where the **DAG import test** job arrives in M5.

*What would break if we removed `permissions`:* the default token permissions
depend on repo settings and may include write access; nothing visible breaks,
but the blast radius of a compromised step grows.
