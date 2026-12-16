# `web/src/components/ReportView.tsx`: the whole report on one screen

## What it is for
**Analogy.** The editor-in-chief's memo laid out on the desk:
- the headline numbers on top;
- the draft with sentences underlined in colour;
- the fact-checker's slip for whichever sentence you point at;
- the to-do list;
- the archive cards;
- the small print.

**Technical.** A client component that takes `answer`, `report` and, optionally, `humanLabels` and `sourceTexts`. It is used by the check page, the gallery and the share page, so all three look the same.

```mermaid
flowchart TD
    RV["ReportView (state: selected claim)"] --> D[disclaimer banner]
    RV --> ST["Stat tiles: grounded, contradicted,<br/>citation precision, recall"]
    RV --> HA["HighlightedAnswer"] -->|onSelect| RV
    RV --> EP["EvidencePanel(selected claim)"]
    RV --> FL["FixList"] -->|show claim| RV
    RV --> SC["SourceCard × n"]
    RV --> FT["footer: all disclaimers, meta, notes"]
```

## Concepts introduced here

### `"use client"` and server vs client components
In the Next.js App Router, components run **on the server by default**: they produce HTML and send no JavaScript for themselves. A file starting with `"use client"` is also sent to the browser and *hydrated*, meaning React attaches event handlers to the server-made HTML. Anything with state or click handlers must be a client component. Pages that only display data (gallery list, dashboard) stay server components, which makes them lighter.

### `useState`
`const [selected, setSelected] = useState(0)`: a value React remembers between renders. Calling `setSelected(2)` re-renders the component with the new value. It is the same hook you used in MERN.

### Lifting state up
The selected claim is needed by two siblings: the highlighted answer (to outline it) and the evidence panel (to show it). So the state lives in their **parent** (`ReportView`), and children get the value plus a callback (`onSelect`). `FixList`'s "show claim" uses the same callback.

## Block by block
- **`Stat`**: a stat tile (label, big value, hint). "Citation precision · estimate" repeats the disclaimer exactly where the number is read.
- **`Section`**: a heading plus content; exported for reuse.
- **`numbers`/`claimNumber`**: maps internal ids ("c0") to the numbers shown ("1"). Without it, source cards said "claims c0, c2" while the page said "Claim 1" (a bug seen in a screenshot, now tested).
- **`selectById`**: used by fixes; selects the claim and scrolls the evidence panel into view (`block: "nearest"` avoids jumping if it is already visible).
- **Layout**: `grid lg:grid-cols-[3fr_2fr]` puts the answer and evidence side by side on large screens and stacks them on phones. `lg:sticky lg:top-4` keeps the evidence panel visible while you scroll a long answer.
- **Footer**: every disclaimer, then the meta line (extractor, verifier and version, seconds if non-zero, cache hits if any) and any notes (fallbacks, truncation). The report says exactly what produced it.

## Tests (`ReportView.test.tsx`)
Uses a real gallery report: all claims focusable; the first selected; the keyboard selects another; all disclaimers shown; no internal ids.
