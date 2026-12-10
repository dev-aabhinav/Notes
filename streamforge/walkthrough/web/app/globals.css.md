# `web/app/globals.css`

Global styles, imported once by `layout.tsx`.

- `@import "tailwindcss";` brings in Tailwind v4: a CSS reset ("preflight")
  that makes browsers consistent, plus generated utility classes for whatever
  class names our components use.
- `:root { --background; --foreground }`: **CSS custom properties**
  (variables). Two colours defined once.
- `@media (prefers-color-scheme: dark)` swaps the values when the operating
  system is in dark mode: dark mode with zero JavaScript.
- `@theme inline { --color-background: var(--background); ... }`: Tailwind v4
  syntax that registers these variables as theme colours, enabling classes like
  `bg-background` and `text-foreground`.
- `body { ... }` applies them, with the system font stack (`system-ui`): no web
  font download. I removed the scaffold's Geist font for the same reason.

## M7 changes
- Chart colours as CSS variables, with separate light and dark values:
  `--chart-series` (#257de0 light, #338ced dark), `--chart-grid`
  (hairlines), `--chart-text` (axis labels). The dark value is picked for
  the dark surface, not an automatic inversion; both were run through the
  palette validator (contrast and lightness checks pass).
