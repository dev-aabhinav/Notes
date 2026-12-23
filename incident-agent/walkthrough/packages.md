# The package folders

`app/`, `agent/`, `tools/`, `rag/`, `verify/`, `chaos/`, `simulator/` and `eval/` each contain one file, `__init__.py`, with a single sentence saying what the package is for.

- **What `__init__.py` does:** it marks a folder as a Python package, so `from tools import ...` works.
- **Why one line in each now:** git does not store empty folders.
- **Why so many packages:** each one is a step you can explain and test alone. `tools/` must never import from `chaos/`, for example, or the agent could reach the true-cause labels.
- **`eval`** is also the name of a Python built-in function. That is harmless for a folder, but we should never write a bare `import eval` in a file that needs the built-in.

`web/`, `runbooks/`, `deploy/` and `eval/results/` hold no Python, so they have a short `README.md` instead.
