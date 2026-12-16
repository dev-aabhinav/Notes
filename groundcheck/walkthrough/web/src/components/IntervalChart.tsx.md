# `web/src/components/IntervalChart.tsx`: dot and whisker

**Analogy.** The wall chart: one dot per fact-checker for their score, with a line showing how much that score could wobble on a different pile of drafts.

**Technical.** For each row: a label, a track with gridlines at 0, 0.25, 0.5, 0.75, 1, a 2px line from `ci_low` to `ci_high`, a dot at `value`, and the value printed at the right.

## Why it looks like this (data-visualisation rules applied)
- **The form fits the job**: comparing a few methods' scores *with uncertainty*. A dot plus interval shows overlap at a glance. Bars would draw the eye to length from zero, which is not the point.
- **One series, one colour** (blue `#257de0`, `#338ced` in dark mode), so no legend. The default method is marked by **bold text**, not a different colour; colour follows the entity, and here every row is the same kind of thing.
- **A ring in the surface colour around the dot** (`ring-2 ring-white`) keeps it readable where it sits on its own interval line.
- **Recessive gridlines** (1px, light grey), with the ticks labelled once at the bottom.
- **Hover layer**: the whole row is the hover target (much bigger than the dot), and its `title` gives "label: metric value (95% CI low to high)". The table above holds the same numbers, which is the accessible "table view".
- **Built with positioned `div`s, not SVG**: percentages reflow on a phone and labels wrap naturally.

## Reading it
Overlapping lines mean the data cannot tell those methods apart. On RAGTruth every line overlaps, and that is the honest result.
