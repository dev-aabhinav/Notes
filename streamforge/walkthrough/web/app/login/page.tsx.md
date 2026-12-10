# `web/app/login/page.tsx` and `web/app/signup/page.tsx`

**Next.js App Router concept: file-based routing.** The folder `app/login/`
with a `page.tsx` becomes the URL `/login`. Same for `/signup` and `/studio`.

Both pages are **Server Components** (no `"use client"`): they render
`<AuthForm mode="login" />` (a Client Component) plus a link to the other
page. A Server Component can include Client Components; only the interactive
part ships JavaScript to the browser.

`<Link href="/signup">` (from `next/link`) navigates without a full page
reload and prefetches the target.

The build output marks them `○ (Static)`: rendered once at build time,
served as plain HTML.
