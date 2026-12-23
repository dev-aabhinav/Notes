# `tests/unit/test_dashboard_json.py`

## What this file is for
These are static checks of the provisioned dashboard JSON and data source
YAML. They read the files and need no Grafana and no database.

| Test | What it proves |
|---|---|
| `test_every_query_uses_the_provisioned_data_source` | Every target points at uid `warehouse`, has non-empty SQL, and the data source logs in as `dashboard_reader` |
| `test_no_secret_in_the_provisioning_files` | The password is `${DASHBOARD_DB_PASSWORD}`, from the environment |
| `test_no_panel_reads_raw_data` | No query mentions `raw_events` (the role couldn't read it anyway, but asking for it is a mistake) |
| `test_fact_table_queries_filter_on_the_partition_column` | Every query on `fact_auth_events` mentions `event_date`, so partitions can be pruned |
| `test_panels_do_not_overlap` | Every panel fits the 24-column grid; no two panels share a grid cell (each panel's cells are put in a set) |
| `test_dashboard_says_the_data_is_synthetic` | The honesty rule, enforced |

**Plain English.** Proofreading the notice board's layout and wording before
it is printed.

## What would break if removed
A dashboard edit could slip in a full-table scan, a panel drawn on top of
another, or the synthetic-data notice deleted, and nothing would notice
until someone looked.
