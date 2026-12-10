# `apps/web/src/health.ts`

## Purpose
Two plain functions (no React) used by the status line on the home page.
Kept out of the component so they can be tested without a browser.

## Block by block
```ts
export async function fetchReadiness(): Promise<ReadinessResponse> {
  const res = await fetch('/api/health/ready');
  return readinessResponseSchema.parse(await res.json());
}
```
- Relative URL `/api/...`: in development Vite's proxy forwards it to the
  API; in production the frontend host will forward it. The code never
  hard-codes a backend address.
- We **don't** check `res.ok` before parsing: a 503 still has a valid body
  saying which dependency is down, and we want to show that.
- `parse()` throws if the body isn't the expected shape (e.g. an HTML error
  page); `App.tsx` catches it and shows "API not reachable".

```ts
export function describeReadiness(r: ReadinessResponse): string
```
Turns the response into a sentence: `'All systems running'` or
`'Unavailable: database, redis'`. `Object.entries(r.checks)` lists
`[name, status]` pairs, so a new dependency added to the schema shows up
automatically.

## Related tests
`apps/web/src/health.test.ts`: the ok sentence and listing several down dependencies.
