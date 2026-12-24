# `anomaly/detectors.py`

## What this file is for
Lists what we watch and decides when a difference deserves an alert.

## The three questions
**Hostel:** the warden calls the police only if (1) this is odd for this hour, (2) it is much more than usual, and (3) it is more than a couple of people.

| Rule | Stops this false alarm |
|---|---|
| Score at least 5 | Ordinary ups and downs |
| At least 3 times expected | 160 instead of 100: a high score, but no attack |
| Minimum number of events | From 1 to 4 at night |

For a drop: score −5, at most a quarter left, and at least 30 expected. At night few logins are expected, so "nobody came" means nothing.

**Why 5 and not 3?** "3 sigma" assumes a bell curve and one test. We run 6 detectors × 288 buckets a day, about 1,700 tests. Rare luck happens every day at that rate.

## Block by block
- **`Detector`** is a frozen dataclass: a row of settings, no logic. Adding a detector is adding a line.
- **`user_burst`** looks at the account with the most failures in each bucket. *The alternative,* a series for each user, is the cardinality problem from M2 again.
- **`Result.anomalous`**: the three rules. The sign matters: more logins than expected is not a drop.
- **`explain`**: "25 failed logins of one account in 5 minutes; about 0.0 expected". An alert that cannot say why is hard to trust.
- **`score_bucket`**: every detector × every method. `history.counts.get(bucket, 0.0)` treats a missing row as zero. *If it skipped missing rows:* a total outage, which writes no rows at all, would never be noticed.
