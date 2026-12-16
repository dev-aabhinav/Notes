# `web/src/app/checks/[id]/page.tsx` and `app/not-found.tsx`

- **`/checks/[id]`**: a thin server page that awaits `params` and renders the client `SavedCheckView` (which fetches from the API). The route is dynamic (ƒ in the build output) because the ids are not known at build time. `robots: { index: false }` asks search engines not to index share links: they hold pasted answers that may be private.
- **`not-found.tsx`**: shown for unknown routes and for `notFound()` calls (an unknown example id).
