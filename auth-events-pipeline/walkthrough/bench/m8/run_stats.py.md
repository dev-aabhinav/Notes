# `bench/m8/run_stats.py`

## What this file is for
It turns the pipeline's own run records (`pipeline_runs`) for a time range
into the numbers the brief asks for:
- **rows processed per run**, typical (p50) and peak (max), split into normal
  runs and spike runs;
- **run time per run and per step**, p50 / p95 / max;
- **load latency**: how long after an event happened it reached the
  warehouse;
- **quarantine share**, by reason.

**Plain English.** The clerk writes a slip after every sitting: how many
lines copied, how long it took. This script reads all the slips from the
session, puts the busy sittings (after a crowd) in one pile and the quiet ones
in another, and reports the typical and worst of each.

## Concepts (first time they appear)
- **p50 / p95 / max.**
  - p50 is the typical run.
  - p95 is a bad-but-normal run.
  - max is the worst seen.
  With 16 runs in a 4-hour session, p95 by nearest rank is the 16th value,
  i.e. the max. The output prints `n` beside every line so nobody reads more
  precision into it than there is.
- **Classifying by the log, not by the counts.** Each run gets a class from
  `session_log.tsv` (deciding "big run = spike run" from the counts would be
  circular):
  - **spike**: the run's interval holds more than half of a spike. This is
    the peak run.
  - **after_spike**: only the run's overlap (the 10 minutes it re-reads
    before its interval) reaches the spike. It extracts as many events as
    the peak run but inserts few: the re-read rows come back unchanged.
  - **normal**: neither.

  The first version had only two classes. A spike's last 1–2 seconds,
  after :00, made every following run "spike" too, mixing about 800 inserts
  with about 5,600 in one class. I saw it in the per-run table and split the
  class.
- **Load latency.** `loaded_at - event_time` for rows **first inserted** by
  these runs (`loaded_at = updated_at`), so re-reads don't count. It is
  dominated by the schedule: an event waits up to 15 minutes for the interval
  to end, plus the minutes until the scheduler starts the run.
- **Quarantine share.** Distinct quarantined events ÷ distinct events seen
  (fact ∪ quarantine), by event time in the range. It counts distinct keys
  because the overlap re-reads, and so re-quarantines, the same bad event.

## Block by block
- `spike_windows(log)`: (start, end) of every `spike` line.
- `classify(start, end, spikes, overlap)`: `shared()` is the seconds two
  time ranges have in common. More than half a spike inside
  [start, end) → spike; any of it inside [start − overlap, end) →
  after_spike. The overlap comes from the same settings as the pipeline
  (`extract_overlap_minutes`), so the bench can't disagree with the config.
- `stats_line(name, values)`: one formatted line with n.
- **The query.** Only `scheduled__*` runs, because manual and backfill runs
  are measured separately, with interval end in (from, to]. Wall time is
  `finished_at - started_at`. `step_seconds` is the JSON each run stores.
- **The tables.** One line per run (the raw data), then blocks for all,
  normal and spike: counts of success and retry, then stats.
- **Typing.** psycopg types rows as `tuple[object, ...]`. Annotating them
  `tuple[Any, ...]` lets the arithmetic pass `mypy --strict` (CI checks
  `bench.m8`).

## Results (4-hour session, 2026-12-23 12:45–16:45 UTC, 16 runs)
- 16 of 16 succeeded on the first try.
- Rows inserted per run: normal p50 760, max 836 (n = 8); spike p50 5,563,
  max 5,740 (n = 4).
- Seconds per run: normal p50 1.366, max 1.490; spike p50 2.604, max 3.257.
- Load latency p50 5.9 min, p95 13.3 min (n = 31,691).
- Quarantine: 50 of 31,741 distinct events, all of them the injected ones.

Raw output: `bench/results/2026-12-23-m8-measurements/run_stats.txt`.

## What would break if removed
The README's rows-per-run and seconds-per-run numbers would have no
reproducible source.
