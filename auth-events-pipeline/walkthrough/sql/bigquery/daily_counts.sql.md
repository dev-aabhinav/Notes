# `sql/bigquery/daily_counts.sql`

## What this file is for
The one BigQuery query in the project: rows per day in the BigQuery copy.
`python -m pipeline bigquery-check` runs it and compares the result with
PostgreSQL.

## Block by block
```sql
SELECT event_date, COUNT(*) AS row_count
FROM `{table}`
WHERE event_date BETWEEN @start_date AND @end_date
GROUP BY event_date
ORDER BY event_date
```
- **Backticks** quote a BigQuery table name containing dots and hyphens
  (`project-id.dataset.table`).
- **`{table}`** is replaced in Python with the validated table id. Table
  names cannot be query parameters in any SQL dialect.
- **`@start_date`, `@end_date`** are **named query parameters**: values sent
  separately from the SQL text, so they can't change its meaning (no
  injection), and the types are explicit (DATE).
- **The `WHERE` on `event_date` is required.** The table has
  `require_partition_filter`, and BigQuery reads only those days'
  partitions (pruning). Without the filter the query is rejected.
- **`maximum_bytes_billed`** (set in code, 100 MiB by default) is a second
  cost guard: BigQuery refuses the job if it would bill more.

## Tests
`test_daily_counts_sql_filters_on_the_partition_column` (unit) and
`test_compare_daily_counts_reports_mismatches` (integration, fake client;
checks the parameters and the byte cap sent with the job).

## Not measured yet
Bytes scanned with and without the partition filter: that needs real
BigQuery (ADR 0008's promise, carried in ADR 0026).
