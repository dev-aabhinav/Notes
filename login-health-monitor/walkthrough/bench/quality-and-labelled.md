# `bench/labelled.py` and `bench/quality.py`

## What these files are for
They answer "how often is the detector right?". For that you need cases whose answer is known. **Hostel:** a training book for guards with 1,400 stories. In each, we know whether there was a thief.

**Everything here is simulated.** No Keycloak, only random numbers. Always say so.

## Two words you must know

| Word | Question | Hostel |
|---|---|---|
| **Precision** | Of all alarms, how many were real? | Of the times the guard shouted, how often was there a thief? |
| **Recall** | Of all incidents, how many were found? | Of all thieves, how many did the guard notice? |

They pull against each other. A guard who always shouts has perfect recall and terrible precision. One who only shouts when hit has the opposite.

## `labelled.py`: inventing weeks
- **5 weeks per try:** 4 weeks of history, 1 week that is judged.
- **15-second steps**, as often as Prometheus looks, so the fixed rules can be tested too.
- **`rng.poisson(visits)`**: independent visitors, the same idea as in the simulator (M1).
- **`rng.binomial(arrived, typo)`**: of so many people, how many mistype? Each one tosses the same unfair coin.
- **Sizes on a logarithmic scale:** as many attacks between 1 and 2 guesses a minute as between 10 and 20. *If drawn evenly:* most would be loud and easy, and recall would look better.
- **Oddities (holiday, busy, typos):** unusual but harmless. *If removed:* the detector would be tested on exactly the pattern it expects. It would look perfect and we would learn nothing.
- **Old incidents in the history:** a real past is not clean.
- **`seed`**: the same number gives the same week, so anyone can repeat it.

## `quality.py`: judging
- **`in_last`**: a running total. The sum of the last 20 steps is one total minus an earlier one. Much faster than adding 20 numbers each time.
- **`held`**: `for:` in numpy. 60 seconds are 5 checks in a row (0, 15, 30, 45, 60).
- **`anomaly_alerts`** calls the project's **real** `score_bucket`. *If we had written it again,* we would be testing the copy.
- **`BUCKET_LAG`**: the time from the end of a bucket to the message, taken from the live runs of M6.
- **`to_messages`**: alerts less than 10 minutes apart are one. A person gets one message, not twelve.
- **`TAIL`**: an alert up to 10 minutes after the end still counts, because averages look back.
- **`reason`**: what was happening at a false alarm. This was the most useful part: "holiday 307" says what to build next, "54%" does not.

## The rule against cheating
All choices were fixed before the first result. If you change the limits until the test looks good, the test data has become training data. The number then means nothing.
