# Walkthrough: `web/src/tabs/Performance.tsx` (M8, ADRs 0011, 0035)

- **Load test**: workload select, start, poll every 500 ms while running; totals as tiles.
- **Two charts, one axis each**: throughput (statements/s) and latency (p50 and p99 in µs). Never two y-axes on one
  chart: different units get different charts.
- Legend kept in series order (`itemSorter={null}`: Recharts sorts alphabetically by default, which put "99th
  percentile" before "median" in the first screenshot).
- **"Show the numbers"**: a table of every window (the accessible view of the charts).
- **Saved benchmarks**: LRU vs LRU-2 as grouped bars with value labels and a link to the raw results; a table of
  headline numbers, each linking to its source file.
- Tooltips are custom components using the text colours (values are never written in the series colour).
