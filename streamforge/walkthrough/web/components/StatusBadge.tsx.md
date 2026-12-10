# `web/components/StatusBadge.tsx`

## What this file is for (plain English first)
A coloured label on each film in the director's list: Uploading (blue),
Queued / Processing (amber), Ready (green), Failed (red), Removed /
Abandoned (grey).

## Block by block
A `Record<VideoStatus, [label, classes]>` so TypeScript errors if a new
status is added without a style; a fallback for anything unexpected; dark
mode colours via `dark:`.

## What would break if removed
The studio list would show raw status strings.
