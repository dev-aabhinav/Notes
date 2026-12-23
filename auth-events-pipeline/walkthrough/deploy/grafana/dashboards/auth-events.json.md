# `deploy/grafana/dashboards/auth-events.json`

## What this file is for
It is the whole **Auth events** dashboard, as Grafana's JSON model:
- 13 panels;
- 12 SQL queries;
- refresh every minute;
- the last 3 days by default, in UTC.

`dashboards.yaml` loads it at startup, and it is also Grafana's home page
(`GF_DASHBOARDS_DEFAULT_HOME_DASHBOARD_PATH` in `docker-compose.yml`).
Screenshot: `bench/results/2026-12-23-m7-summaries/dashboard.png`.

**Plain English.** The notice board itself:
- a header that says the data is invented;
- six big numbers (how busy, how many failures, anything suspicious,
  anything set aside, how far behind the clerk is);
- charts and tables from the warden's report.

```mermaid
flowchart TB
    TXT["About: all data is synthetic (full width)"]
    subgraph Row1["Stat tiles, live from fact_auth_events (last 24 h)"]
        direction LR
        S1[Logins] ~~~ S2[Failed logins] ~~~ S3[Failure rate] ~~~ S4[Suspicious findings] ~~~ S5[Quarantined] ~~~ S6[Minutes behind]
    end
    subgraph Row2["Charts"]
        direction LR
        C1[Logins per hour] ~~~ C2[Pipeline: events per run]
    end
    T1["Suspicious activity table (full width)"]
    subgraph Row4["Tables and bars"]
        direction LR
        T2[Highest failure rates] ~~~ C3[Admin actions per day]
    end
    T3["Latest pipeline runs (full width)"]
    TXT ~~~ Row1 ~~~ Row2 ~~~ T1 ~~~ Row4 ~~~ T3
```

## Concepts (first time they appear)
- **Panel.** One visualisation: a stat tile, a time series, a table or a
  text box.
  - `gridPos` places it on a 24-column grid (`x`, `y`, `w`, `h`).
  - `targets` holds its queries.
- **Stat panel.** One big number, coloured by **thresholds** (for example
  green < 30 minutes behind, orange < 60, red otherwise).
- **Time series panel.** Lines or bars over time. The query must return a
  column called `time`, with `format: time_series`.
- **Long vs wide frames.**
  - *Wide:* one column per series (`Logins`, `Failed logins`).
  - *Long:* rows of `time, metric, value`, which Grafana pivots into one
    series per `metric`.
  - "Admin actions per day" uses the long form, so a new kind of action
    appears automatically.
- **Grafana macros.**
  - `$__timeFilter(col)` expands to `col BETWEEN '<from>' AND '<to>'`, using
    the dashboard's time picker.
  - `$__timeFrom()` and `$__timeTo()` expand to the two ends.
- **Field overrides and value mappings.** Per-column display rules. For
  example, the "Then logged in" column maps `true` to a red **YES**.
- **`insertNulls`.** Breaks a line wherever two points are further apart
  than the given time. Without it, the chart draws a straight line across a
  day when the stack was stopped, which looks like data.

## Panel by panel
| # | Panel | Reads | Why this source |
|---|---|---|---|
| 1 | About this dashboard | (text) | Says the data is synthetic, what is live and what is rebuilt hourly, and that IPs are hashes |
| 2-4 | Logins, Failed logins, Failure rate (24 h) | `fact_auth_events` | Live (refreshed every minute); a rolling 24 hours doesn't match the summaries' calendar days |
| 5 | Suspicious findings (3 days) | `suspicious_activity` | Today and the two days before = the rebuild's lookback; red from 1 |
| 6 | Quarantined (24 h) | `quarantine_events` (allowed columns only) | Validation failures; orange from 1 |
| 7 | Minutes behind | `pipeline_state` | Age of the oldest watermark: normally 15-30, red at 60 (when the health check alerts) |
| 8 | Logins per hour | `summary_logins_hourly` | The rebuilt hourly report; breaks the line on gaps over 2 hours |
| 9 | Pipeline: events per run | `pipeline_runs` | Extracted / inserted / unchanged (the overlap re-read) / quarantined per successful run |
| 10 | Suspicious activity | `suspicious_activity` | The findings, newest first, with peak and "Then logged in" |
| 11 | Highest login failure rates | `summary_user_failures_daily` | Users with 3+ failures over the time range, with failures split by disabled and no-such-user |
| 12 | Admin actions per day | `summary_admin_actions_daily` | Stacked bars per action |
| 13 | Latest pipeline runs | `pipeline_runs` | The last 20 runs with status coloured |

### Details worth knowing
- **Every fact-table query has an `event_date` filter** next to its
  `event_time` filter:

  ```sql
  event_time > now() - interval '24 hours'
  AND event_date >= ((now() - interval '24 hours') AT TIME ZONE 'UTC')::date
  ```

  The time filter alone is correct, but it can't prune partitions. The
  redundant day filter lets PostgreSQL skip every older day. A unit test
  checks that every fact query mentions `event_date`.
- **Failure rate tile:**
  `count(*) FILTER (WHERE LOGIN_ERROR)::numeric / nullif(count(*), 0)`.
  - `nullif(x, 0)` turns 0 into NULL. With no login attempts, the tile shows
    "no value" instead of failing with division by zero.
  - The unit is `percentunit`, so 0.205 is shown as 20.5%.
- **The failure-rate table recomputes the rate over the range** as
  `sum(failures) / (sum(logins) + sum(failures))`, not as an average of daily
  rates. An average of ratios weights a day with 1 attempt the same as a day
  with 100.
- **Spray subjects are shown as `IP <first 12 hex characters>`**: enough to
  tell them apart, and still only a keyed hash (ADR 0020).
- **`Day` is `event_date::text`.** A `date` column comes back to Grafana as a
  timestamp, and the first screenshot showed `2026-12-23 00:00:00.000`.
- **`editable: false`** at the dashboard level, matching
  `allowUiUpdates: false`.

## How the file was made
The JSON was generated by a short Python script, so the 12 queries were
readable SQL strings while being written; the JSON in git is the source of
truth. To change the dashboard, edit the JSON (or export it from Grafana
after editing in a scratch copy) and restart Grafana.

## Edge cases and the tests that cover them
| Case | Test |
|---|---|
| Every panel query runs **as `dashboard_reader`** on a migrated database (macros expanded) | `tests/integration/test_dashboard_queries.py::test_panel_query_runs_as_the_dashboard_role` (12 cases, one per query) |
| A query returns the expected value, not just "runs" | `test_the_logins_panel_sees_the_row` |
| Every query uses the provisioned data source | `tests/unit/test_dashboard_json.py::test_every_query_uses_the_provisioned_data_source` |
| No query reads `raw_events` | `test_no_panel_reads_raw_data` |
| Fact queries filter on the partition column | `test_fact_table_queries_filter_on_the_partition_column` |
| Panels fit the 24-column grid and don't overlap | `test_panels_do_not_overlap` |
| The text says "synthetic" | `test_dashboard_says_the_data_is_synthetic` |
| Live: every panel rendered in Chromium, no panel errors | `bench/results/2026-12-23-m7-summaries/dashboard.png` |

## What would break if removed
- **The `event_date` filters.** The tiles would scan every daily partition
  every minute: fine at 10,000 rows, slow at 10 million.
- **`insertNulls`.** Charts draw straight lines over outages, and a reader
  would take them for data.
- **`nullif`.** The failure-rate tile errors on a quiet day.
- **`::text` on the day.** Dates show as midnight timestamps.
