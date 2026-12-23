# `.github/workflows/ci.yml`

## What this file is for
On every push to `main` and every pull request, GitHub starts a fresh machine and runs the checks. **Hostel:** a second guard repeats the inspection and does not take your word for it.

## Line by line
- **`on:`** when to run.
- **`permissions: contents: read`**: the job's GitHub token can read code but not change it. *If removed:* a compromised dependency might get write access, depending on the repo's settings.
- **`runs-on: ubuntu-latest`**: a fresh Linux machine that already has Docker, which promtool needs.
- **`timeout-minutes: 10`**: the default limit is 6 hours, so a hung job would waste a lot of time.
- **`actions/checkout@v7`**: downloads the code. *If removed:* the machine is empty.
- **`actions/setup-python@v7`** with `"3.13"`: the quotes matter. Unquoted `3.10` would be read as the number 3.1.
- **`cache: pip`**: reuses downloaded packages until `requirements-dev.txt` changes.
- **`run: ./scripts/check.sh`**: needs the file to be executable (`chmod +x`), which git remembers.

## Trade-off
`@v7` accepts updates within version 7. Pinning a full commit hash is stricter and safer against a hijacked action, but harder to read and maintain.

## Added in M1: the `end-to-end` job
It runs beside `checks`, on its own machine.
- **`cp .env.example .env`**: placeholder passwords. The stack lives for minutes on a private machine, so no real secret is needed.
- **`docker compose up -d --build --wait`**: `--wait` returns only when every service is running or healthy, and fails otherwise.
- **A simulated 10 a.m. and a peak of 600:** the traffic is the same whenever CI runs. A normal environment variable wins over `.env`. *Before M5* only the peak was raised (3000). That worked until a push arrived at 3 a.m. simulator time: 2% of the peak was too little, one panel stayed empty and the job failed. A test must not depend on the time of day.
- **`if: failure()`**: print logs only when something broke. The machine is deleted afterwards, so this is the only evidence.

## Added in M3: the `alert-path` job
Runs `alert_test.sh` on its own machine with normal traffic, beside the other two jobs.

## Added in M4 and M5
- **`anomaly-path`**: the slow night attack, at a simulated 3 a.m.
- **`faults`**: two quick faults that do not depend on traffic. All nine would take over an hour.
