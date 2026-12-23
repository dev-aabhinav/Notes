# `simulator/__main__.py`

## What this file is for
Starts visits at the right rate and runs them side by side.

## Block by block

**`visit`**: one person's story. Log in (4% mistype first), refresh up to 3 times, and 60% log out. The rest just close the tab, as people do.

**Threads:** a visit mostly waits, so 100 threads are cheap. While one waits for the network, others run.

**`self.lock`**: `results[x] += 1` is really read, add, write. Two threads doing it at once can lose a count. The lock lets one in at a time.

**`start`: the open loop.** `acquire(blocking=False)` means "take a slot if one is free, otherwise do not wait".
- **Closed loop:** the next user comes only after the previous one finishes. If Keycloak slows down, traffic drops too, and the problem hides itself. This is called **coordinated omission**.
- **Open loop:** people arrive on schedule, whatever the server does. That is real life.

**`run_one`**: catches errors, because a thread pool **swallows exceptions silently**. *Without this*, a bug would show up only as missing traffic. `finally` always gives the slot back; otherwise 100 errors would block all traffic.

**`run`**: every second, look up the rate, draw a Poisson number, start that many visits. Once a minute, print a summary.

**Why `sleep(1)` is good enough:** each loop takes slightly more than a second, so traffic is a little below target. We do not claim an exact rate, so that is acceptable.
