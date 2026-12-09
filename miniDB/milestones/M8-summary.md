# M8 summary: the web dashboard

## What was built and why
M7 made the engine observable over HTTP; M8 makes it *visible*. Anyone with a browser can run SQL against the
live database, watch a B+ tree split, see the buffer pool fill, crash a database for real, and load-test the
engine, while a live feed narrates what the engine does.

```mermaid
flowchart TD
    subgraph Browser
        APP["App: tabs in the URL hash"] --> C["Query console"]
        APP --> T["B+ tree (d3-hierarchy + SVG)"]
        APP --> P["Buffer pool & log"]
        APP --> CL["Crash lab"]
        APP --> PF["Performance (Recharts)"]
        LIVE["live store: one EventSource"] --> APP
    end
    C -->|"POST /api/query"| S["minidb_server"]
    T -->|"GET /api/tree, /api/tree/path"| S
    P -->|"GET /api/bufferpool, /api/wal (1 s)"| S
    CL -->|"/api/crashlab"| S
    PF -->|"/api/loadtest"| S
    S -->|"SSE tick every 250 ms"| LIVE
```

- **Server additions:** `BPlusTree::SearchPath` and `GET /api/tree/path` (the search animation); a bounded
  load test inside the server (`/api/loadtest`, ADR 0035, the option you chose).
- **Dashboard (`web/`)**: React 18 + TypeScript + Vite (ADR 0009). Five tabs, a live event feed and header rates
  from one SSE connection (ADR 0036); the tree drawn with d3-hierarchy (ADR 0010); charts with Recharts 3 (ADR
  0011) in colours validated for colour-blind separation in both themes.
- **Tests:** 14 unit tests (Vitest) for the pure logic; 5 end-to-end tests (Playwright) driving every tab in
  Chromium against a fresh real server; a new CI job runs both.

## Verified results
| Check | Result | Source |
|---|---|---|
| C++ tests in Release, ASan+UBSan, TSan | 252 / 252 in each | local; CI |
| Dashboard unit tests (Vitest) | 14 / 14 | `web/src/lib/*.test.ts` |
| End-to-end tests (Playwright, real server, every tab) | 5 / 5 | `web/e2e/dashboard.spec.ts` |
| Load test, 4 threads, point lookups through SQL (6 runs of 5 s) | 10,253-11,790 statements/s; p50 0.14-0.26 ms; p99 1.6-2.7 ms | `bench/results/loadtest_2026-12-09.md` |
| Log flushes caused by read-only SELECTs | 20 SELECTs = 20 fsyncs, 40 log records | same file |
| JavaScript at first load | 157 KB (52 KB gzipped); charts 431 KB loaded with their tab | `npm run build` output |
| Palette: worst colour-blind pair distance (≥ 8 required) | 12.6 light / 12.8 dark (deutan) | the palette validator, run during M8 |

Shared cloud VM (4 vCPUs, KVM), not a dedicated machine. Single 5 s runs vary by about 15%.

## Problems found and fixed
| Problem | How it was found | Fix |
|---|---|---|
| **Body-less POSTs took 10 s** (`curl -X POST`, as in the README): httplib waited for a body until the read timeout | a captured 409 said "cooling down" instead of "already running"; curl's timer showed 10.0 s | handlers that take a `ContentReader` never read a body (0.4 ms); raw-socket test, checked against the old code |
| **Every read-only SELECT forces an fsync and writes 80 bytes of log** | the header showed 625 KB/s of log during a read-only load test | **not fixed in M8** (it changes durability code): measured and planned for M9 |
| The tree view's root was off-screen for big indexes | screenshot review | scroll to centre the root or the current search page |
| Latency legend in the wrong order (Recharts sorts alphabetically) | screenshot review | `itemSorter={null}` |
| Query panel misaligned next to the schema panel | screenshot review | CSS margin rule scoped |
| Header "queries 0/s" during an 11,000/s load test | screenshot review | renamed "API queries" (the load test shows in commits) |
| Initial bundle 654 KB | build warning | lazy tabs: 157 KB |
| Recharts 2 is no longer maintained | npm deprecation warning | Recharts 3 (supports React 18) |
| A walkthrough diagram had a made-up page id | re-reading before commit | replaced with generic names |
| `vite.config.ts` type errors (`process`, `test`) | `tsc --noEmit` | Node types; `defineConfig` from `vitest/config` |
| e2e selector matched three elements | Playwright strict mode | address the schema list explicitly |

## Key decisions and trade-offs
| Decision | Trade-off |
|---|---|
| Load test inside the server (ADR 0035) | Measures the engine's SQL path, not HTTP; loads the shared demo for 5 s, so one run at a time with a cooldown. |
| One SSE connection, snapshots polled only while their tab is open (ADR 0036) | Little bandwidth; a closed tab's view is stale until opened. |
| Token in `sessionStorage` | One session per browser tab (no 409 fights between tabs); a new tab starts with no tables. |
| Tree redrawn on change, not animated node by node | Simple and correct; the search path and change outlines carry the animation. |
| Hand-made SVG tree, Recharts for charts | Full control where it matters (the tree); a library for standard charts. |
| Saved benchmark numbers copied into the app with links | Honest and checkable, but must be updated when a benchmark is re-run. |

## Decisions for you before M9 / M10
1. **Read-only transactions** (new, measured): skip BEGIN/COMMIT records and the fsync when a transaction wrote
   nothing. Expected: much higher read throughput and no log growth from reads. Recommend doing it in M9 with the
   crash tests extended.
2. **Log truncation** (from M7): still the main deployment blocker (1.59 GB after seeding).
3. **Hosting** (ADR 0012 backend, ADR 0013 Vercel for the dashboard): prices to be checked before choosing.

## How to run it
```bash
./build/minidb_server --data data --port 8080
cd web && npm ci && npm run dev        # http://localhost:5173
npm test && npm run build && npm run e2e
bench/loadtest.sh build /tmp 3
```

## 10 interview questions (with model answers)

**1. How does the dashboard stay live without hammering the server?**
One Server-Sent Events connection per page delivers events and all counters four times a second; components
read a shared store. Heavier snapshots (1,024 buffer pool frames) are polled once a second only while their tab
is open, and the tree refetches only when the stream reports a split or merge on a page it shows.

**2. How do you compute rates like "commits per second" in the browser?**
The server sends cumulative counters; the client keeps 60 s of samples and divides differences by elapsed time.
A counter that goes down means the server restarted, so the new value itself is the difference.

**3. How is the B+ tree drawn?**
The server sends a breadth-first snapshot of pages with their children; d3-hierarchy computes positions with a
fixed node size so siblings never overlap; React renders SVG. Pages not in the snapshot are counted per parent,
and a page listed twice (a split between two page reads) is drawn once.

**4. How does the search animation get its path?**
A server endpoint parses the key for the index's column types, encodes the prefix's lower bound and calls
`SearchPath`, which descends with read latch crabbing and records each page. The client steps through the
pages on a timer and scrolls each into view.

**5. Why run the load test inside the server instead of from the browser?**
The browser is limited to 10 requests per second per visitor and its latency would be dominated by the network.
Inside the server, 4 threads with their own SQL sessions measure the engine itself, per 250 ms window, with
p50 and p99 from per-thread latency buffers swapped out four times a second.

**6. What did the load test reveal?**
About 11,000 point lookups per second with 4 threads, p99 around 2 ms, and that every read-only autocommit
SELECT writes BEGIN/COMMIT records and forces an fsync: 20 SELECTs, 20 fsyncs. Read-only transactions do not need
either, which is the next optimization.

**7. Tell me about a bug you found by measuring rather than reading code.**
A captured 409 said "cooling down" one second into a 5-second load test. Timing the request showed the POST
itself took 10 seconds: curl sent no Content-Length, and httplib read the body until its read timeout. Browsers
always send Content-Length: 0, so the dashboard never noticed. Handlers that need no body now never read one.

**8. How do you test a frontend that depends on a real database server?**
Pure logic (rates, layout, formatting) is unit-tested with Vitest. Playwright starts a fresh server and the dev
server, then drives every tab like a user: run SQL, read a caret under an error, grow an index until it splits,
run a real crash test and a load test. CI runs both.

**9. How did you make the charts accessible?**
Colours come from a palette validated by a script for colour-blind separation and contrast in both themes; where
contrast is low the rule is visible labels or a table, so charts have legends or value labels and the load test
has a table view. Nothing relies on colour alone: dirty pages have a dot, durable log records a check mark.

**10. Why keep the visitor token in sessionStorage?**
Each visitor session allows one request at a time. With localStorage every tab would share one session and get
409s from each other; sessionStorage gives each tab its own session, and the token disappears with the tab.

## 5 teach-back questions for you
1. Draw what happens in the browser and the server, step by step, when you press "Insert 200 keys" on an empty
   demo index, until the yellow outlines disappear.
2. Given two samples 5 s apart with hits 10,000 -> 12,000 and misses 500 -> 1,000, what hit rate does the header
   show? And if the second sample's hits are 300 (the server restarted)?
3. Why does `WorkerLog` exist? Describe what would happen to the measurement with one shared vector and one mutex.
4. Explain exactly why `curl -X POST` took 10 seconds and why the dashboard never did.
5. The load test's `mixed` workload reports ~11,000 statements/s. Why is that not the throughput of a 10%-write
   workload, and what would you change to measure one?
