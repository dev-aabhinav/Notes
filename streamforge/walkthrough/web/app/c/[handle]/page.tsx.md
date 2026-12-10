# `web/app/c/[handle]/page.tsx`

## What this file is for (plain English first)
A director's own listing: `/c/alice` shows the channel's name, handle and
description, then its finished films, newest first, 24 at a time.

## Concepts introduced here
- **Dynamic route segment** `[handle]`: the folder name in brackets makes
  `/c/anything` match; `useParams()` reads it.
- **`encodeURIComponent`** on the handle before putting it into the API
  path, so odd input cannot change the URL's structure.
- **Letter avatar**: the first letter in a coloured circle; there are no
  profile pictures yet.

## Block by block
- `useCardPages<ChannelPage>("/channels/<handle>")`; the channel comes from
  the first page (`page.first?.channel`).
- Not loading and no channel → "Channel not found" with the error text.
- Header with avatar, name, `@handle`, description (`whitespace-pre-wrap`
  keeps line breaks), skeleton while loading.
- `VideoGrid` with `showChannel={false}`; the empty state differs for the
  owner ("Upload one") and visitors.

## What would break if removed
Channel links on cards and in the header would be 404s.
