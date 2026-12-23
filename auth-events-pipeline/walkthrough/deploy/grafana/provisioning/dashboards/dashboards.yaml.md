# `deploy/grafana/provisioning/dashboards/dashboards.yaml`

## What this file is for
It tells Grafana to load every dashboard JSON file in
`/var/lib/grafana/dashboards`, into the folder **Auth events**. Compose
mounts `deploy/grafana/dashboards` there, read-only.

**Plain English.** "The notices on this board come from that drawer of
printed sheets; nobody scribbles on the board itself."

## Block by block
- `providers`: a list; there is one file provider here.
- `folder: Auth events` is the folder the dashboards appear in.
- `disableDeletion: true`: deleting the dashboard in the UI is refused,
  because the file would bring it back anyway.
- `allowUiUpdates: false`: you can't save over the dashboard from the UI.
  You change the JSON in git and restart Grafana. Dashboard changes then get
  reviewed like code, and the repo always matches what runs.
- `options.path` is where the JSON files are, inside the container.

## Trade-off
Tuning a panel takes an extra step: edit in the UI, export the JSON, commit.
In return the dashboard can never drift away from git. For a project whose
dashboard is part of the deliverable, that is the right side of the trade.

## What would break if removed
Grafana would start with no dashboard. With `allowUiUpdates: true`, UI edits
would be saved in Grafana's own database and lost on the next fresh volume.
