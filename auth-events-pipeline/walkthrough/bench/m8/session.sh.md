# `bench/m8/session.sh`

## What this file is for
It drives the **long measurement session**: for a number of hours it starts
simulator scenarios at fixed minutes, on top of the always-on normal traffic,
and logs exactly when each one ran. `run_stats.py` uses that log to sort runs
into "normal" and "spike".

**Plain English.** A timetable for the hostel. Normal comings and goings all
day; once an hour a crowd arrives (spike); once an hour someone tries a
locked door again and again (brute force); once in the session someone tries
one key on every door (spray). The clerk's notes are judged against this
timetable.

```mermaid
gantt
    dateFormat HH:mm
    axisFormat %H:%M
    section Hour h (from START)
    spike 10x, 10 min        :s, 00:05, 10m
    brute-force, 1 min       :b, 00:35, 1m
    spray, 2 min (h = 1 only):p, 00:50, 2m
    section Pipeline runs
    run at :15 reads the spike :r, 00:15, 1m
```

## Concepts (first time they appear)
- **Absolute schedule.** `sleep_until` sleeps until a wall-clock time
  computed from START, not "sleep N seconds after the last step". A slow
  scenario therefore never shifts the ones after it, and the spike always
  falls in the same 15-minute run (the one at :15).
- **Seeds.** Each scenario gets a fixed seed (100 + h, 200 + h, 300), so the
  same session can be replayed with the same synthetic people and choices.

## Block by block
- `set -euo pipefail`: stop on any error, unset variable or failed pipe
  stage.
- `cd "$(dirname "$0")/../.."` runs from the repository root wherever it is
  called from, so `docker compose` finds the project.
- `scenario at mode seed ...`:
  - waits, then runs `docker compose run --rm -T simulator run --mode ...`
    (`-T`: no TTY, because the session runs in the background);
  - keeps the last line of output, the simulator's JSON counts;
  - appends a tab-separated line: start, end, mode, seed, output.
- The hour loop:
  - spike at +05 for 10 minutes;
  - brute-force at +35, with `--success` on odd hours (the attacker gets in
    on the last try, which the rules flag as the most serious case);
  - spray at +50 in hour 1 only.
- At the end it waits for START + HOURS and writes `session end`, so the log
  shows the session really lasted the whole time.

## How M8 ran it
```bash
setsid nohup bench/m8/session.sh 2026-12-23T12:45:00Z 4 \
  bench/results/2026-12-23-m8-measurements/session_log.tsv &
```
- `setsid nohup` detaches the script from the terminal, so it survives the
  shell that started it.
- START is on a quarter hour, so each spike sits in exactly one scheduled
  run.

## What would break if removed
There would be no record of when the spikes happened, so "typical vs peak
rows per run" could not be split honestly. The classes would have to be
guessed from the counts themselves, which is circular.
