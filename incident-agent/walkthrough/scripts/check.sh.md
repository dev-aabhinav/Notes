# `scripts/check.sh`

Runs every check, both on your machine and in CI.

- **`#!/usr/bin/env bash`**: run this file with bash, wherever it is installed.
- **`set -euo pipefail`**: the most important line.
  - `-e`: stop at the first command that fails. *If removed,* a lint error would be printed, the tests would then pass, and the script would report success, because a script returns the result of its last command.
  - `-u`: an undefined variable is an error, not an empty string.
  - `pipefail`: a pipeline fails if any part of it fails.
- **`cd "$(dirname "$0")/.."`**: go to the repo root, so the script works from any directory. *If removed,* running it from `scripts/` would check only that folder.
- **`ruff check .`**: likely mistakes.
- **`ruff format --check .`**: reports wrong formatting but changes nothing. CI should judge the code, not edit it. To fix it, run `ruff format .`.
- **`mypy`**: types. Its settings are in `pyproject.toml`.
- **`pytest -q`**: the tests, with short output.

The quickest checks come first, so a small mistake shows up fast.
