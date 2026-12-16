# `web/src/app/evaluation/page.tsx`: the dashboard (`/evaluation`)

## What it is for
**Analogy.** The editor-in-chief's wall: every fact-checker's test results, with error bars, the date of the test, and where the filed report is.

**Technical.** A server component rendered at build time from `evaluation.json` (made by `eval/build_dashboard.py`). There are no client-side fetches and no JavaScript for the tables.

## Sections
1. An intro: every number is copied by a script from a saved run, and the scores measure *support by the given sources*, never truth.
2. An in-page nav (anchor links to each section).
3. One `MetricTable` per table:
   - **Columns**: method, each metric as "value [ci_low, ci_high]" (intervals in smaller grey text), and a Run link "date · commit" to the run folder at that commit (hover shows the exact command).
   - The default method's row is bold.
   - Below it, an `IntervalChart` of the table's main metric, when there is more than one row.
   - Tables: FEVER and RAGTruth verification, retrieval, extraction, citation (test, test_ood), credibility.
4. **Calibration**: ECE with its interval, the reliability diagram with a caption explaining under- and over-confidence, and the confusion matrix.
5. **Latency**: cold and warm mean, p50, p95 and max from the benchmark, with hardware and per-request work.
6. **Not measured yet**: the list from the script. Missing numbers are stated, not hidden.

## `Cell`
Numbers alone (latency) or intervals. `tabular-nums` makes digits equal width so columns line up. `whitespace-nowrap` keeps a value and its interval together.

## Design choice worth defending
The tables come first and the charts second. The table is the complete, accessible record; the chart is the quick visual comparison of the same numbers.
