# `groundcheck/__init__.py` and `groundcheck/py.typed`

## What they are for
**Analogy:** the name plate on the desk's door, with the current edition number.

**Technical:** a folder with an `__init__.py` is a Python *package*: `import groundcheck` runs this file. We use it for a docstring and `__version__`, the single version string the API reports at `/health` and eval runs will record.

## Line by line
- Docstring: one-line description of the package (shown by `help(groundcheck)`).
- `__version__ = "0.1.0"`: semantic versioning (MAJOR.MINOR.PATCH). It is duplicated in `pyproject.toml`; rather than adding tooling to sync them, `tests/test_api_health.py::test_package_version_matches_pyproject` fails if they differ. Simple and impossible to forget.

## `py.typed`
An empty marker file (PEP 561). It tells type checkers like mypy "this package ships its own type hints; trust them". Without it, code importing `groundcheck` from an installed copy would see it as untyped.

## What would break if removed
- `__init__.py`: Python 3 would still import the folder as a "namespace package", but `from groundcheck import __version__` would fail and the API would not start.
