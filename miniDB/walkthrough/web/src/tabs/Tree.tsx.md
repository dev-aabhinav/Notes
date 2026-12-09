# Walkthrough: `web/src/tabs/Tree.tsx` (M8, ADR 0010)

**Library analogy.** A wall map of one catalogue: routing drawers (orange) above the drawers that hold the cards
(blue). You can ask "where is 4242?" and watch a light move drawer by drawer. In your own practice catalogue you
can add cards and watch a full drawer split in two.

```mermaid
sequenceDiagram
    participant U as visitor
    participant T as Tree tab
    participant S as server
    U->>T: Search 4242
    T->>S: GET /api/tree/path?index=users_id&key=4242
    S-->>T: pages [root, leaf], found
    loop each page, at the chosen speed
        T->>T: step += 1: highlight page and edge, scroll it into view
    end
    U->>T: Insert 200 keys (demo index)
    T->>S: INSERT INTO demo VALUES ... (shuffled)
    S-->>T: live events: split 2754 -> 2755, new_root 2756
    T->>T: outline 2754 and 2755 in yellow, refetch the tree
```

- **Index picker** from `/api/tables` (shared and your own indexes).
- **Drawing**: SVG from `layoutTree`; edges are cubic curves parent -> child; leaves linked by dashed lines.
  Each node shows its first and last keys and `p<page> · N keys`; the full list (first 20) is in a tooltip
  (`<title>`). Zoom scales the drawing.
- **Search animation**: `step` advances on a timer (`useEffect` with cleanup), speed from the slider.
- **Scroll to focus**: a big index has 120+ leaves, so the root sits far right of where the scroll area starts
  (found in the first screenshot: the root was off-screen). The view scrolls to centre the root, or the page the
  search is on.
- **Live redraw**: `onEvents` filters split / merge / new_root / root_collapse events touching a shown page;
  outlines those pages for 2.5 s and refetches at most every 500 ms (a burst of 50 splits = one refetch).
- **Demo index**: creates `demo (k INTEGER NOT NULL)` with a UNIQUE index in the visitor's namespace, then inserts
  shuffled keys (so splits happen across the tree, not only at the right edge). After a reload it continues after
  the largest key instead of colliding with existing ones.

## React features
- **`useRef`**: a mutable box that survives renders without causing them (the pending-refetch timer, the next demo
  key, the scroll container element).
- **`useMemo`**: recompute the layout only when the snapshot changes.
