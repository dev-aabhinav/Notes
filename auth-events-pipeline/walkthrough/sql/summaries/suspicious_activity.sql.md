# `sql/summaries/suspicious_activity.sql`

## What this file is for
It finds two attack patterns in a day's failed logins and writes one row per
finding into `suspicious_activity`:
- **`brute_force_user`**: one account fails at least **10 times within any
  10 minutes**.
- **`password_spray_ip`**: one IP fails against at least **5 different
  accounts within any hour**.

**Plain English.** This is the warden's **red list**:
- **Brute force:** someone rattles the same door again and again with
  different keys.
- **Password spray:** one stranger walks down the corridor trying one key
  in every door. It is quieter per door, so a per-door count never notices
  it; you have to count *per stranger*.

```mermaid
flowchart TD
    F["failures: LOGIN_ERROR rows for the days,<br/>user_disabled left out"] --> PU["per_user: count(*) OVER<br/>last 10 min of the same account"]
    PU --> BF["brute_force: peak >= 10"]
    F --> PI["per_ip: self-join, distinct accounts<br/>in the hour before each failure"]
    PI --> IP["ip_peak: peak >= 5"]
    F --> IT["ip_totals: day totals per IP"]
    IP --> SP["spray = ip_peak JOIN ip_totals"]
    IT --> SP
    BF --> U["INSERT ... UNION ALL"]
    SP --> U
    U --> SA[(suspicious_activity)]
```

## Concepts (first time they appear)
- **CTE (`WITH name AS (...)`).** A named subquery used like a temporary
  table by the later parts of the same statement. It splits a long query
  into readable steps.
- **Window function.** A calculation over a set of rows related to the
  current row, *without* collapsing them the way GROUP BY does. Each row
  keeps its identity and gains a column (`in_window`).
- **`PARTITION BY` (in a window).** Splits the rows into groups, here per
  day, realm and account. Not to be confused with table partitioning.
- **`RANGE BETWEEN '10 minutes' PRECEDING AND CURRENT ROW`.** The window
  frame: rows whose `event_time` is within 10 minutes before the current
  row's time. Compare `ROWS BETWEEN 9 PRECEDING`, which means "the previous 9
  rows" whatever their times.
- **Sliding window vs fixed buckets.**
  - Fixed buckets are 10:00–10:10, 10:10–10:20 and so on. Six failures at
    10:08 and six at 10:11 give two buckets of 6, under a threshold of 10.
    The attack hides.
  - A sliding window ending at 10:11 sees all 12.
- **Self-join.** Joining a table to itself (`failures f JOIN failures g`), to
  pair each row with related rows of the same table.
- **`IS DISTINCT FROM`.** Like `<>`, but NULL-safe:
  - `NULL IS DISTINCT FROM 'x'` is true;
  - `NULL <> 'x'` is NULL, which counts as false in a WHERE.
  So failures with no error code stay in.
- **`UNION ALL`.** Stacks the results of two SELECTs, keeping duplicates
  (no extra sort to remove them, as plain `UNION` would do).

## Block by block

### Header comment
It records three things:
- what each rule means;
- why `user_disabled` is excluded: the false positive found on live data;
- the known limitation (windows don't cross midnight).

The thresholds appear as `%(bf_failures)s` and so on: they are parameters
from `pipeline/summaries.py`.

### `failures`
- `LOGIN_ERROR` rows for the days, with `user_key` (the same definition as
  the per-user summary).
- **`AND error IS DISTINCT FROM 'user_disabled'`.**
  - The first version counted every failure, and on the live stack it
    flagged `leela.singh92`: 42 failures, peak exactly 10 in 10 minutes.
  - Every one was `user_disabled`. The simulator's resident kept logging in
    after an admin disabled the account on Dec 19.
  - A disabled account fails *whatever the password*, so these attempts
    can't be password guessing.
  - They are still visible per user, in
    `summary_user_failures_daily.user_disabled` and the dashboard's
    failure-rate table.

### `per_user`: the brute-force window
```sql
count(*) OVER (PARTITION BY event_date, realm, user_key ORDER BY event_time
               RANGE BETWEEN %(bf_window)s::interval PRECEDING AND CURRENT ROW) AS in_window
```
- For every failure, this counts the same account's failures in the 10
  minutes up to and including it.
- `::interval` casts the parameter (a Python `timedelta`) for the frame.
- **Ties count together:** with `RANGE`, rows at the same timestamp as the
  current row are all inside the frame.

### `brute_force`
- Groups per account.
- `peak = max(in_window)`: the worst 10 minutes of the day.
- `HAVING max(in_window) >= 10` keeps only accounts that crossed the
  threshold. (`HAVING` filters groups; `WHERE` filters rows.)
- It also keeps the day's first and last failure, the total count and the
  distinct IPs.

### `per_ip`: the spray window, by self-join
- **Why not a window function again:** PostgreSQL does not allow
  `count(DISTINCT ...)` in a window, and a spray is about *distinct accounts*.
- So each failure `f` is joined to the same IP's failures `g` from the hour
  before it:

  ```sql
  AND g.event_time BETWEEN f.event_time - %(spray_window)s::interval AND f.event_time
  ```

  Then `count(DISTINCT g.user_key)` is the number of accounts in that hour.
- **Cost:** failures are a few percent of events, and
  `fact_auth_events_ip_idx (ip_hash, event_time)` supports the join. On the
  live warehouse the whole 5-day rebuild of all four tables took 0.04 s.
- `WHERE f.ip_hash IS NOT NULL`: events without an IP can't belong to an IP.

### `ip_peak`, `ip_totals`, `spray`
- `ip_peak` keeps IPs whose best hour reached 5 accounts.
- `ip_totals` computes the day's totals for every IP.
- `spray` joins them (`USING (event_date, realm, ip_hash)`), so each finding
  has both the peak and the day's context.

### The INSERT
- Two SELECTs, combined with `UNION ALL`, filling the same columns.
- For spray, `username` is NULL (the subject is an IP), `distinct_ips` is 1
  and `succeeded_after` is false.
- **`succeeded_after`** (brute force only):
  ```sql
  EXISTS (SELECT 1 FROM fact_auth_events s
           WHERE s.event_type = 'LOGIN' AND s.user_id = b.user_id
             AND s.event_date BETWEEN b.event_date AND b.event_date + 1
             AND s.event_time BETWEEN b.first_seen AND b.last_seen + '10 minutes')
  ```
  - It asks: did this account log in successfully during the attack or
    within 10 minutes after it?
  - `event_date BETWEEN day AND day + 1` lets PostgreSQL prune partitions,
    and still finds a success just after midnight.
  - `EXISTS` stops at the first match.
  - `user_id` is NULL for unknown names, and `NULL = NULL` is not true, so
    an unknown name never "succeeded". That is correct: it doesn't exist.

## Live results (`bench/results/2026-12-23-m7-summaries/`)
| Day | Rule | Who | Peak | Source |
|---|---|---|---|---|
| Dec 19 | brute_force_user | rohan.rao32 | 44 | the M1 survey's one-minute brute-force run |
| Dec 23 | brute_force_user | rohan.rao32 | 45 in 10 min, then logged in | `--mode brute-force --minutes 1 --success` |
| Dec 23 | password_spray_ip | one hashed IP | 13 accounts | `--mode spray --minutes 2` (15 accounts sprayed; 2 were disabled, so excluded) |

No finding came from normal traffic (5 days, 10,696 events).

## Edge cases and the tests that cover them
| Case | Test (`tests/integration/test_summaries.py`) |
|---|---|
| 10 failures in 9 min flagged; 9 not; 12 spread 4 min apart not | `test_brute_force_needs_ten_failures_within_ten_minutes` |
| Attack across a clock boundary still caught (sliding window) | `test_brute_force_window_slides_across_clock_boundaries` |
| Success after the attack → `succeeded_after` | `test_brute_force_followed_by_a_successful_login_is_marked` |
| 5 accounts in 50 min flagged; 4 not; 6 over 2.5 hours not | `test_password_spray_needs_five_accounts_from_one_ip_within_an_hour` |
| Disabled account still in use is not brute force or spray | `test_a_disabled_account_still_being_used_is_not_brute_force` |
| Ordinary typos and give-ups flag nothing | `test_normal_failures_flag_nothing` |

## What would break if removed
- **`RANGE ... PRECEDING`** (counting the whole day instead). A user with 12
  typos spread over the day would be flagged. Mutation 2 fails the
  brute-force test.
- **The 1-hour bound in the self-join.** An office sharing one IP, where 6
  people each mistype once across a day, becomes a "spray". Mutation 3 fails
  the spray test.
- **The `user_disabled` filter.** The live false positive comes back.
  Mutation 6 fails the disabled-account test.
- **`WHERE f.ip_hash IS NOT NULL`.** Events without an IP would all join to
  each other as if they were one IP.

## Known limitation
Everything is per `event_date`. An attack from 23:55 to 00:05 is judged as
two 5-minute halves and may stay under the threshold. A production version
would read 10 minutes (or an hour) into the neighbouring day. This is
accepted in ADR 0027 and said in the docs.
