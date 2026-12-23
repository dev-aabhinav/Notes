# `grafana/build.py` and the provisioning files

## What these files are for
`build.py` writes the dashboard JSON. The provisioning files tell Grafana what to load at startup. **Hostel:** a drawing of the screen wall, so it can be rebuilt exactly after a fire.

## Provisioning
- **`uid: prometheus`**: a fixed ID. Dashboards refer to it, so renaming the data source does not break them.
- **`password: $GRAFANA_DB_PASSWORD`**: filled in from the environment, so it is not in git.
- **`user: grafana`** can only read. Anyone who can edit a panel can type SQL, so the database itself must refuse changes.
- **`allowUiUpdates: false`**: the browser cannot save changes. Git is the only source.

## `build.py`, block by block

**Colours:** ordinary lines use a set that colour-blind readers can tell apart. Green, amber and red are reserved for good, warning and critical. If a normal line were red, red would stop meaning "act".

**`metric()` and `sql()`**: the two kinds of query.

**`panel()`**: what all panels share. `chr(65 + i)` gives each query the letter Grafana expects: A, B, C.

**`number()`**: one large figure. Colours change at limits.
- The base colour is **grey**. In the first version it was green, and a broken panel showed "no data" in reassuring green. I found that by looking at a screenshot.

**`chart()`**: a line chart.
- `axisSoftMin: 0`: the axis starts at zero. Otherwise a change from 98 to 99 looks like a cliff.
- `soft_max`: the same protection at the top, for values that are normally tiny.
- `colours` is fixed **by name**, so "failed" stays orange when another line disappears.
- Never two different scales on one chart: the crossing point would mean nothing.

**`up_or_down()`**: a tile per target. The first version drew seven lines at the value 1, all on top of each other.

**`dashboard()`**: computes positions. Grafana's grid is 24 columns wide.

**`POOL_SIZE = 20`**: Keycloak does not expose the pool's maximum, so it is written here and in the Compose file. A test compares the two.

## `$__timeFilter(bucket_start)`
A Grafana macro. It becomes "between the start and end of the time range on screen".
