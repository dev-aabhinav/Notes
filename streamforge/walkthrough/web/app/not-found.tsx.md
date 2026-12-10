# `web/app/not-found.tsx`

## What this file is for (plain English first)
The "no such screen in this cinema" page for any URL that matches no page.

## Concepts introduced here
- **Next.js special file**: `app/not-found.tsx` is rendered automatically
  with HTTP status 404 for unmatched routes.

## Block by block
A heading, one sentence, a link back to the home feed. A server component
(no `"use client"`): it needs no browser state.

## What would break if removed
Next would show its default, unstyled 404 page.
