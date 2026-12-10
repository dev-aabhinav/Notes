# `web/lib/hooks/useWidth.ts`

## What this file is for (plain English first)
Measures how wide a box is right now, and again whenever it changes, so a
chart can be drawn at exactly that width.

## Concepts introduced here
- **ResizeObserver**: the browser calls us when an element's size changes
  (window resize, phone rotation, sidebar opening), not just the window.
- **Draw at real size vs scale a drawing**: scaling a fixed 800 px SVG down
  to a phone would shrink the text to 5 px. Drawing at the real width keeps
  11 px labels 11 px everywhere.

## Block by block
`ref` to attach, `width` state (0 until measured; the charts draw nothing
until then), observer disconnected on unmount.

## What would break if removed
Charts would need a fixed width and would overflow or shrink on phones.
