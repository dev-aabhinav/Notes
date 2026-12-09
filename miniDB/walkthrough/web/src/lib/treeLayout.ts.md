# Walkthrough: `web/src/lib/treeLayout.ts` (M8, ADR 0010)

**Library analogy.** Drawing the catalogue's map: each drawer as a box, the router drawers above the drawers
they point to, the bottom row linked left to right.

- Input: the server's breadth-first snapshot (`nodes[0]` is the root; internal nodes list their children's page ids).
- `build` turns it into the nested shape `d3.hierarchy` wants. Two guards:
  - a child page **not in the snapshot** (it was capped at `max_nodes`) is counted in `hiddenChildren` ("+N not
    shown");
  - a page **seen twice** is drawn once. The snapshot is read page by page while writers may split nodes, so a moved
    child can appear under two parents; `seen` prevents a duplicate and an infinite structure.
- `tree().nodeSize([w, h])` (d3) gives each node x/y with fixed spacing: siblings never overlap, however many there are.
- The result is shifted so the leftmost box starts at x = 8 (d3 centres the root at 0, so leftmost nodes have negative x).
- `leafLinks`: leaf -> next leaf, only when both are shown.
- `summarizeKeys`: a node holds up to ~190 keys; it shows the first few and the last (`1 · 2 … 82`).

## Tests (`treeLayout.test.ts`)
Children below and left-to-right, no overlap, links and leaf links; hidden children counted; a page listed under
two parents drawn once; empty snapshot; key summaries.
