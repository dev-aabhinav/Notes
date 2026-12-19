# `web/src/app/examples/[id]/page.tsx`

Explained together with the gallery list in [`examples/page.tsx.md`](../page.tsx.md) ("One example"): static generation with `generateStaticParams`, `dynamicParams = false`, awaiting `params`, and the human-annotation note.


## M9 change
"Open in the checker" is rendered only when `API_URL !== null`. On the $0 site there is no checker to open it in. The page is still static, because `API_URL` is fixed at build time.
