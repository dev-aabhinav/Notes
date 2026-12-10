# `api/internal/httpapi/channel_handlers.go`

## `handleGetChannel`: GET /api/channels/{handle} (public)
- Lower-cases the handle, so `/api/channels/ALICE` works.
- Unknown → 404 `not_found`. Otherwise channel + up to 24 ready videos.
- `channelPageSize = 24`: a named constant, divisible by 2, 3, 4 and 6 so a
  responsive grid always fills complete rows.

## `handleUpdateMyChannel`: PATCH /api/channels/me
- The owner comes from the session (`userFrom(r.Context()).ID`), never from the
  request body or URL: there is no parameter an attacker could change to edit
  someone else's channel.
- **PATCH vs PUT:** PATCH = partial update of a resource, PUT = replace it
  entirely. Here both fields are sent each time; PATCH still describes the
  intent ("modify my channel") and leaves room for optional fields later.
- Name trimmed, 1-100 characters; description up to 5000.

## M6 changes
`handleGetChannel` moved to `feed_handlers.go` (it is now a paged card
list). This file keeps only the channel update handler.
