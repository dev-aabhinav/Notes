# `anomaly/backfill.py`, `simulator/attack.py` and `scripts/anomaly_test.sh`

## `backfill.py`
Invents two weeks of past counts, because a new installation has no "last week".
- It uses the simulator's own traffic pattern with random arrivals.
- **It refuses if there is more than a day of history.** *If removed:* invented counts could mix with real ones.
- **`random.Random(7)`**: a fixed start value, so the result is the same every time.
- **Be honest about it:** nobody logged in for these counts. They let the method run. They say nothing about how good it is.

## `attack.py`
Two wrong passwords a minute for one fake account, at simulated night. This is **the demo**: every fixed limit stays quiet, `SuspiciousActivity` fires.

**Why two and not five?** I began with five, half the limit of `ManyFailedLogins`, and wrote that the fixed limits stay quiet. The test showed that I was wrong: `LoginSuccessRateLow` fired 11 seconds **before** the anomaly alert. At night few people log in, so 25 failures push the success rate down to 14%. With two a minute there are fewer than 20 attempts in 5 minutes, and that rule has no opinion.

**`scripts/zone_at.sh 3`** prints a time zone where it is about 3 a.m. now, so the demo works at any hour. In names like `Etc/GMT-5` the sign is reversed: it is 5 hours *ahead* of UTC.

**Since M5** it has a second mode, `credential-stuffing`: 30 names a minute, one password each, from three addresses. Guesses start at **fixed times** (`begin + number * pause`), so slow answers do not slow the attack down: open loop, as in M1.

## `anomaly_test.sh`
Backfill, attack, wait for the alert. It then checks four things: the right detector fired, no fixed limit did, the seasonal method saw it, and every query of the Anomalies dashboard returns data.

```mermaid
timeline
    title Slow attack on one account
    Attack begins : wrong passwords every 30 seconds
    The first complete bucket begins : up to 5 minutes later, only on a new installation
    That bucket ends : 5 minutes later
    The collector has read it : up to 40 seconds
    The job scores it : up to 15 seconds
    Prometheus sees it and Alertmanager sends : up to about 1 minute
```

The 5-minute bucket is by far the longest part. That is the price of statistics compared with a fixed limit.
