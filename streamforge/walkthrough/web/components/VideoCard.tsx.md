# `web/components/VideoCard.tsx`

## What this file is for (plain English first)
One film's poster in a listing: the picture with its running time in the
corner, the title, the channel, "12 views · 3 days ago". Two shapes: a tall
card for grids, and a row (small poster beside text) for the watch page's
related column. Plus grey placeholder cards while a list loads.

## Concepts introduced here
- **`aspect-video`**: a 16:9 box reserved before the image loads, so the
  page does not jump when posters arrive (layout shift).
- **Plain `<img>` instead of `next/image`**: the poster is already a sized
  JPEG on the CDN. `next/image` would route each one through the Next.js
  server to resize it, adding load and, on most hosts, cost. The lint rule
  is disabled on that line with the reason written next to it.
- **`loading="lazy"`**: off-screen posters are fetched only when scrolled
  near.
- **Skeletons**: placeholders with the same shape as the real content,
  pulsing, `aria-hidden`.
- **`line-clamp-2`**: long titles cut after two lines with an ellipsis.

## Block by block
- `Poster({src, duration})`: dark box, optional image, duration badge.
  `src` can be null (studio list before a video is ready).
- `VideoCard({video, now, layout, showChannel})`: `meta` line; "row" layout
  is one link; "grid" layout has the poster+title link and a separate
  channel link (a link inside a link is invalid HTML). `showChannel=false`
  on a channel's own page.
- `CardSkeletons({count})`.

## What would break if removed
Feed, channel page and related list would have nothing to render.
