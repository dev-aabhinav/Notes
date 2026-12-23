# `.github/workflows/ci.yml`

Tells GitHub to run the checks on a fresh machine. That catches "works on my machine" problems, such as a file you forgot to commit.

- **`on: push: branches: [main]`** and **`pull_request`**: when to run.
- **`permissions: contents: read`**: each run gets a temporary GitHub token. This one can only read the code. *If removed,* the token might have more rights, depending on the repo's settings, and a malicious package installed during the run could use them.
- **`runs-on: ubuntu-latest`**: a fresh Linux machine each time.
- **`timeout-minutes: 10`**: stops a run that hangs. *If removed,* it could run for hours and use up the free minutes.
- **`actions/checkout@v7`**: downloads the code. *If removed,* the machine is empty and `check.sh` does not exist.
- **`actions/setup-python@v7`** with `"3.13"`: the quotes matter as a habit. Without them, YAML reads `3.10` as the number 3.1.
- **`cache: pip`** with `cache-dependency-path`: keeps downloaded packages between runs until `requirements-dev.txt` changes.
- **`./scripts/check.sh`**: the same script as on your machine (ADR 0015).
