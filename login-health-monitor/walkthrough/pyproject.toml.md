# `pyproject.toml` and `requirements-dev.txt`

## `pyproject.toml`
Settings for ruff and pytest. There is no `[project]` section, because this is a set of services, not a package to install.

- **`target-version = "py313"`**: ruff assumes Python 3.13.
- **`line-length = 100`**: a readability choice.
- **`select = [...]`**: which rule families are on. `E`/`F` basic errors, `I` import order, `B` likely bugs, `UP` old syntax, `S` security.
- **`per-file-ignores` for tests**
  - `S101` bans `assert`, because Python removes asserts when run with `-O`. In pytest, `assert` is the normal way to test.
  - `S603`/`S607` warn about running other programs. The tests run `git` with fixed arguments, so there is no user input to abuse.
  - They are switched off only for tests, so service code is still checked.
- **`testpaths = ["tests"]`**: where pytest looks.

## `requirements-dev.txt`
Exact versions (`==`) of pytest, PyYAML and ruff. *If unpinned:* a new ruff release could add a rule and turn CI red without any change of ours.
