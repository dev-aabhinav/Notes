# Walkthrough: `web/src/styles.css` (M8)

- **Colour roles as CSS variables** (`--surface-1`, `--text-secondary`, `--series-1`...), defined once for dark
  (the default) and once for light (`prefers-color-scheme: light`). Components never use raw colours.
- **The data colours** are the first three slots of a categorical palette (blue, orange, aqua) **validated by a
  script**, not by eye: lightness band, chroma, colour-blind separation (worst pair ΔE 12.6 light / 12.8 dark under
  deuteranopia simulation, ≥ 8 required) and contrast. Light mode's orange and aqua are below 3:1 contrast on
  white, which the validator flags; the rule is then "visible labels or a table": every chart has a legend or
  labels, the buffer pool legend shows counts, and the load test has a table view.
- **Never colour alone**: dirty pages get a dot, pinned pages a ring, durable log records a ✓, pending ones a text
  label; status colours (green, red) always come with words.
- Layout: CSS grid for the main area (content + 300 px feed column, one column under 1,000 px), flexbox rows.
- `.console > .panel + .panel { margin-top: 0 }`: found in the first screenshot (the query panel sat lower than
  the schema panel inside the grid).
- `.sr-only`: text only screen readers see (the editor's label).
