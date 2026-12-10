# `web/app/page.tsx`

The home page (`/`). In M0 a static placeholder that says what the project is
and that it is at M0; the real home feed (latest and trending videos) replaces
it in M6.

- A **Server Component** with no data and no interaction, so Next.js
  **pre-renders it at build time** to static HTML (the build output shows
  `○ /  (Static)`). It costs nothing to serve.
- Tailwind classes: `mx-auto max-w-2xl` (centred column, max ~42rem wide),
  `px-6 py-24` (padding), `text-4xl font-bold` (big heading), `opacity-80`
  (softer secondary text that still works in light and dark mode).
- `<main>` (not `<div>`): a semantic element; screen readers can jump to the
  main content.
## M6 changes
The page is now the real **home feed**: "Latest videos", the newest ready
videos 24 at a time with "Load more" (`useCardPages("/videos")` +
`VideoGrid`), skeletons while loading, and an empty state linking to the
studio. It is a client component (`"use client"`) because it fetches in
the browser. "Trending" is not here yet: it needs view counts (M7), and we
will not fake them.

## M7 changes
- Two tabs, **Latest** and **Trending** (`role="tablist"`/`tab`,
  `aria-selected`). Trending reads `/videos/trending`; with nothing
  watched in the last 7 days it says "Nothing trending yet" rather than
  padding the list with unwatched videos.
