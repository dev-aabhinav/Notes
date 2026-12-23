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
- (M0) A comment marked where the **DAG import test** job would arrive; it arrived in M5, see below.

*What would break if we removed `permissions`:* the default token permissions
depend on repo settings and may include write access; nothing visible breaks,
but the blast radius of a compromised step grows.


## M5: the `dags` job (added 2026-12-23)
A second job runs in parallel with `python`:
1. `docker build -f deploy/airflow/Dockerfile -t auth-events-pipeline-airflow:ci .`
   builds the same image Compose runs.
2. `docker run --rm -v "$PWD:/repo:ro" -w /repo -e PYTHONPATH=/repo/dags ...
   bash -c "pip install -q pytest==9.2.0 && python -m pytest -p no:cacheprovider -v tests/dags"`
   - The repo is mounted read-only. `-p no:cacheprovider` stops pytest from
     trying to write `.pytest_cache` into it.
   - `PYTHONPATH=/repo/dags` does what Airflow does (it puts the DAGs folder
     on `sys.path`), so `import _shared` works.
   - pytest is installed only in this throwaway container, never in the
     image.

**Why inside the image and not `pip install apache-airflow` in the runner?**
The test then checks the exact combination that runs in production: Airflow
3.4.1, its pinned libraries, and our package installed with `--no-deps`. A
different install could pass in CI and fail in the real image.

*What would break if we removed this job:* a DAG import error (a typo, a
missing import, a secret read at parse time) or a wrong timetable would only
show up when the scheduler parses the file. The DAG would just vanish from
the UI.
