# `web/src/app/examples/page.tsx` (`/examples`) and `examples/[id]/page.tsx`

## The gallery list
A server component that reads `gallery` (bundled JSON) and renders one card per example: kind ("Real AI answer" or "Constructed"), title, why (`line-clamp-3` cuts it at 3 lines), and the headline numbers (grounded %, claims, contradicted, fixes). The intro states how the examples were chosen (fixed rule, not cherry-picked) and the build date, commit and verifier. A visitor can see these are real outputs of a specific version.

## One example (`/examples/[id]`)

### Static generation
- `generateStaticParams()` returns every example id, so Next renders **all 7 pages to HTML at build time**.
- `dynamicParams = false` makes any other id a 404 instead of trying to render it.

This is SSG (static site generation): the pages need no server code and no API at run time. That is why the gallery works in demo mode and when the API is down.

### `params` is a Promise
In Next 15+ a page receives `params: Promise<{ id: string }>` and must `await` it. Pages are `async` server components, which is allowed on the server.

### Content
- Title, why, and provenance.
- For real answers, a sentence explaining the dashed underline (what human annotators flagged) and that agreement *and disagreement* are shown as they came out.
- "Open in the checker" links to `/?example=<id>`.
- Then `ReportView` with `humanLabels` and `sourceTexts`.

`generateMetadata` sets each page's `<title>` from the example.
