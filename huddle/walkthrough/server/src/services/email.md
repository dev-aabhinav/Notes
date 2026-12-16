# `server/src/services/email/*`: sending email

Files: `types.ts`, `console.ts`, `brevo.ts`, `index.ts`, `templates.ts`. Small and closely related, so
one walkthrough covers all five.

**Hostel analogy.** The office has a "post letter" tray. During rehearsals (dev/tests) letters go
into a box on the desk that anyone rehearsing can open (`outbox`). In the real hostel, the same tray
hands letters to the postal service (Brevo). The clerks writing letters don't care which.

## Concepts first used here

### Interface + implementations (dependency inversion)
`EmailSender` is a TypeScript **interface**: a contract ("has `send(message): Promise<void>`").
`ConsoleEmailSender` and `BrevoEmailSender` both `implements EmailSender`. The auth service depends
on the interface only, so we can swap implementations without touching it.

### Class basics
`class X { private readonly a: T; constructor(...) {...} method() {...} }`. `private` = only usable
inside the class (checked by TypeScript); `readonly` = can't be reassigned after construction.

## `types.ts`
`EmailMessage { to, subject, text }` and the `EmailSender` interface.

## `console.ts`
- `outbox: EmailMessage[]` keeps every email; tests read codes from it (`lastTo(to)` uses
  `Array.prototype.findLast`, the newest matching email).
- Logs the email with pino. That's how you see the code in development.
- Never allowed in production: `env.ts` refuses `EMAIL_PROVIDER=console` when `NODE_ENV=production`,
  because codes in production logs would let anyone with log access take over accounts.

## `brevo.ts`
- `fetch` POST to `https://api.brevo.com/v3/smtp/email` with the `api-key` header and a JSON body
  (`sender`, `to`, `subject`, `textContent`).
- `fetchImpl` constructor option: tests pass a fake `fetch` (**dependency injection**), so CI
  never sends real email or needs a key.
- `AbortSignal.timeout(10_000)` cancels the request after 10 s: a hung provider must not hang our request.
- On a non-2xx response throws an error containing only the status, never the body (which could
  echo sensitive data into our logs).
- Tested in `email.test.ts`.

## `index.ts`
`createEmailSender(env, logger)` picks the implementation from `EMAIL_PROVIDER`. `env.BREVO_API_KEY!`:
the non-null assertion is safe because `env.ts` already guaranteed the key when the provider is brevo.

## `templates.ts`
Plain-text emails with the code in the **subject** too (`"123456 is your Huddle verification code"`)
so it's visible in notification previews. Each says how long it's valid and what to do if you
didn't ask for it.
