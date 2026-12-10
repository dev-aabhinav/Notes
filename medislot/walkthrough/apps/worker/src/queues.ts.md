# `apps/worker/src/queues.ts`

## Purpose
One object holding every queue name. The API (which **adds** jobs) and the
worker (which **takes** them) both import it, so they can't disagree on a
spelling. A typo like `'sytem'` would otherwise create a second queue that no
worker ever reads: jobs pile up silently.

```ts
export const QUEUE_NAMES = { system: 'system' } as const;
```
`as const` makes the type the literal `'system'` instead of any `string`, and
makes the object read-only. We use this instead of a TypeScript `enum`
because enums generate code, which Node's type stripping can't run (see ADR 0001).

M4 adds: `holds`, `reminders`, `waitlist`, `schedule`.
