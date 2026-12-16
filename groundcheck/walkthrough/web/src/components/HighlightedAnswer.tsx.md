# `web/src/components/HighlightedAnswer.tsx`

**Analogy.** The draft with the red-pen underlines, now in three pen styles: a solid line for backed sentences, a wavy line for contradicted ones, a dotted line for unknown ones. A dashed violet line marks what a human reviewer flagged (gallery only).

**Technical.**
- `segment()` (see `lib/segments.ts.md`) produces the pieces.
- Plain pieces render as `<span>`. Claim pieces render as a `<span role="button" tabIndex={0} aria-pressed>`.

## Why a span with a role, not a `<button>`
A `<button>` is `inline-block`: a long sentence inside it would not wrap across lines. A span wraps normally. To keep it accessible we add what a button would have:
- `role="button"`: screen readers announce it as a button;
- `tabIndex={0}`: reachable with Tab;
- `onKeyDown` for Enter and Space (`preventDefault` stops Space from scrolling the page);
- `aria-pressed`: announces which claim is selected;
- `aria-label="Claim 2: Contradicted"`.

## Styling details
- `box-decoration-clone`: when a highlight wraps to two lines, each line gets its own padding and rounded ends instead of looking cut off.
- A focus outline (`focus:outline-blue-600`) for keyboard users, and a dark outline for the selected claim.
- `whitespace-pre-wrap` keeps the answer's own line breaks.

## `HighlightLegend`
Shows each style next to its word, plus the human-annotation style when relevant. The legend is what makes the colours learnable.
