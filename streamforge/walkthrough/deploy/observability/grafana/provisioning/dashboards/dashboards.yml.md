# `deploy/observability/grafana/provisioning/dashboards/dashboards.yml`

## What this file is for (plain English first)
Tells Grafana to **load every dashboard file from a folder** and put them
in a "StreamForge" folder. The JSON files in git are the truth; changes
made in the UI are not saved back (`allowUiUpdates: false`), so nobody
fixes a panel by hand and loses it on the next restart.

## Block by block
- One file provider `streamforge`, folder `StreamForge`, path
  `/var/lib/grafana/dashboards` (mounted from `grafana/dashboards/`).

## What would break if removed
Grafana would start with no dashboard.
