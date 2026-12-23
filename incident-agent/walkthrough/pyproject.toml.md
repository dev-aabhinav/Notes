# `pyproject.toml` and `requirements-dev.txt`

## `pyproject.toml`
Settings for the tools. There is no `[project]` table, because this repo is run as services and not installed as a package.

**ruff** (finds likely mistakes and formats code)
- `target-version = "py313"`: use the rules for Python 3.13.
- `select = [...]`: the groups of rules that are on.
  - `E`, `F`: basic errors, such as an unused import or an unknown name.
  - `I`: import order. `UP`: outdated syntax.
  - `B`: likely bugs, such as a list used as a default argument.
  - `S`: security, such as SQL built by joining strings.
  - `ASYNC`: slow, blocking calls inside async functions. *Why it matters here:* one blocking call in FastAPI freezes every other request, including incoming alerts.
- `per-file-ignores` for tests: `S101` bans `assert`, which pytest is built on. `S603` and `S607` warn about running other programs, and the tests run `git` with fixed arguments. They stay on everywhere else.

**mypy** (checks types without running the code)
- `strict = true`: every function needs type hints. *If removed,* mypy skips functions without hints, so a misspelled state field in a graph node would only show up when an incident runs.
- `packages`: what to check. A new top-level package must be added here, or it is silently skipped.

**pytest**
- `testpaths = ["tests"]`: where to look.

## `requirements-dev.txt`
Exact versions (`==`). *If they were not pinned,* a new ruff release could add a rule and turn CI red without any change of ours.
