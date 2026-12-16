# `web/src/lib/format.ts`: words, icons and colours

- **`LABELS`**: for each verdict, a word, an icon (✓ ✗ ?), Tailwind classes for a chip, and a highlight style. **Colour is never the only signal**: the icon and word are always shown, and the highlight underline differs in *shape* (solid / wavy / dotted). That helps colour-blind readers and black-and-white printing. The colours follow the status palette idea from the data-visualisation guidance: green = supported, red = contradicted, amber = not enough info.
- **`CITATION_STATUS`**: one plain sentence per status, the same meaning as in `citation_check.py`.
- **`score(v)` / `percent(v)`**: format numbers; `null` → "n/a". Undefined is not zero: no citations means citation precision is *undefined*, and showing "0.00" would be a lie.
- **`refs(["1","3"])`** → "[1], [3]".

`Record<Label, …>` makes TypeScript require an entry for **every** label. If the API added a fourth label, this file would fail to compile until it was handled.
