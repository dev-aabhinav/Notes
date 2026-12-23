# `deploy/airflow/Dockerfile`

## What this file is for
It builds the image every Airflow container runs: the official Airflow 3.4.1
image plus our `pipeline` package.

**Analogy.** Airflow is a ready-built office with its own carefully chosen
furniture (pinned libraries). We carry in one filing cabinet (the pipeline
package) and promise not to rearrange the furniture (`--no-deps`). Then an
inspector checks that everything we brought fits what's already there
(`pip check`).

## Concepts met here for the first time
- **Constraints file.** Airflow publishes, for each release and Python
  version, the exact version of every library it was tested with. The
  official image is installed from it. Installing something that upgrades one
  of those libraries can break Airflow at runtime.
- **`pip install --no-deps`.** Install this package only, and touch nothing
  else.
- **`pip check`.** Verify that every installed package's declared
  requirements are satisfied. It exits non-zero otherwise, which fails the
  build.
- **Editable install (`-e`).** The package is imported from its source folder
  (`/opt/pipeline/pipeline`) instead of being copied into site-packages.
- **Build isolation.** By default pip builds a package in a fresh temporary
  environment and *downloads* the build tool (setuptools) into it.
  `--no-build-isolation` uses the setuptools already installed.

## Block by block
- **`FROM apache/airflow:3.4.1-python3.12`.** The exact release from ADR 0003,
  on Python 3.12 (ADR 0004). It already contains pandas 3.1.2, psycopg 3.3.9
  (binary) and requests 2.34.2, which I checked with `pip list` inside the
  image before writing this.
- **`WORKDIR /opt/pipeline` and three `COPY --chown=airflow:0` lines.** These
  copy `pyproject.toml` + `README.md` (needed to build the package metadata),
  `pipeline/` and `sql/`. `--chown` makes the files owned by the image's
  `airflow` user (uid 50000), group 0. Tests, docs and DAGs are not copied:
  DAGs are mounted at runtime, and `.dockerignore` keeps `.env` and the venv
  out of the build context.
- **`RUN pip install --no-cache-dir --no-deps --no-build-isolation -e .`**
  - `--no-cache-dir`: don't keep pip's download cache in the image (smaller).
  - `--no-deps`: Airflow's pinned libraries stay exactly as tested.
  - `--no-build-isolation`: no download of setuptools. This came from a
    problem: in this environment, the first build failed trying to fetch
    setuptools through a TLS-intercepting proxy. Using the image's setuptools
    84 makes the build need no network at all, which is better anywhere.
  - `-e`: `pipeline/db.py` finds migrations at
    `Path(__file__).parents[1] / "sql"`. With a normal install, `__file__`
    would be in site-packages and the `sql/` folder would not be next to it.
- **`&& pip check`.** It fails the build if, say, pyproject.toml one day asks
  for `pandas>=4` and the image has 3.1.2. This catches the mismatch at build
  time, not at 3 a.m. in a task.
- **`&& python -c "import pipeline.orchestration, pipeline.maintenance"`.** A
  smoke test that the package imports in this Python.
- **`WORKDIR /opt/airflow`.** Back to Airflow's home, so `airflow` commands
  behave as in the official image.

## What would break if removed
- **`--no-deps`:** pip might upgrade pandas or psycopg beyond Airflow's
  constraints. The image builds, and something in Airflow fails later.
- **`pip check`:** a version mismatch would show up as an import error in a
  running task instead of a failed build.
- **`-e` (with this layout):** `python -m pipeline migrate` would find no SQL
  files and apply nothing.

## Verified
`docker build` succeeds. Inside the image,
`pipeline.db.SQL_DIR = /opt/pipeline/sql` with the three migration files. The
`pipeline-migrate` service printed `{"applied": []}` (all already applied).
The CI job `dags` builds this same Dockerfile.
