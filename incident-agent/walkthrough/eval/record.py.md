# `eval/record.py` and `eval/timing.py`

The big exercise: every emergency is played through on the running system, and everything is written down.

**`order`** mixes the faults anew in each round. *With a fixed order*, one fault would always come after the same other one, and traces of it could look like a pattern. The **seed** makes the "random" order repeatable.

**`record`**: wait until all is quiet, wait the gap, close the old incidents, break something, wait for the finished incident. `with active(...)` undoes the fault, even after an error.

**`--gap-minutes`**: evidence covers 15 minutes. With a shorter gap, the agent also sees traces of the fault before. For the time per step this does not matter. For judging a diagnosis it does, so the default is 16.

**A failed run is saved as an error** and not repeated until it works. *If we left failures out*, the result would look better than the system is.

**`step_seconds`** (in `timing.py`) uses the timeline that every incident has anyway. Each step writes an entry when it is done, so the time between two entries is the time of a step. The clock starts when the alert arrives and stops when the message is sent.

**`percentile`**: "p95 = 9 s" means that 95 of 100 runs took 9 seconds or less. The median tells you about a normal day, the p95 about a bad one. With 24 runs, the p95 is simply the second longest.
