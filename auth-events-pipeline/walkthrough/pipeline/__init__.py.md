# `pipeline/__init__.py` and `simulator/__init__.py`

Both files contain only a one-line docstring.

**What `__init__.py` does:** it marks a folder as a Python **package**, so
`import pipeline.config` works. Code in `__init__.py` runs on the first import
of the package; we keep it empty so importing `pipeline` never has side effects
(no network calls, no environment reads at import time). Airflow imports DAG
files constantly, and an import with side effects would run on every parse.

**Why `simulator/` is a separate package from `pipeline/`:** the simulator
*produces* source data; the pipeline *consumes* it. Keeping them apart means the
pipeline can never accidentally depend on simulator code (in production there is
no simulator, just real users). The simulator is built in M1.

*Remove `pipeline/__init__.py`:* Python would treat the folder as a "namespace
package"; imports still mostly work, but setuptools' package discovery and mypy
behave differently and less predictably. An explicit `__init__.py` is the clear
choice.
