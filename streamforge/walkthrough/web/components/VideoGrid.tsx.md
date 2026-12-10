# `web/components/VideoGrid.tsx`

## What this file is for (plain English first)
The listings board: a responsive grid of video cards that handles every
state (loading skeletons, error, empty, the cards, "Load more").

## Concepts introduced here
- **Responsive breakpoints** (Tailwind, mobile first): `grid-cols-1`, then
  `sm:` 2 (≥640 px), `lg:` 3 (≥1024 px), `xl:` 4 (≥1280 px). The e2e test
  checks one column on an iPhone 13.
- **Partial failure**: if "Load more" fails, the videos already shown stay
  and a small error appears under them; only a failure with nothing shown
  gets the full error box.

## Block by block
Props come straight from `useCardPages` (`{...feed}` spread in the pages)
plus `empty` (what to say when there are no videos) and `showChannel`.
`useNow()` gives one shared "now" for all cards.

## What would break if removed
Home and channel pages would each duplicate the same state handling.
