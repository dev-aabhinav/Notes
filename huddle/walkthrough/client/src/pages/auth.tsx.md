# `client/src/pages/auth.tsx`: log in, sign up, verify, forgot, reset

## What it does
The five pages of the account flow, sharing a `Field` component.

```mermaid
flowchart LR
    S[Sign up] -->|201| V["/verify?email=..."]
    L[Log in] -->|EMAIL_NOT_VERIFIED| V
    V -->|code OK: logged in| F[Feed]
    L -->|OK| From["page you wanted (state.from) or /"]
    L --> FP[Forgot password] -->|always 200| R["/reset-password?email=..."]
    R -->|OK: logged out everywhere| L
```

## Concepts first used here

### Labels and `htmlFor`
`<label htmlFor="email">` + `<input id="email">` links them: clicking the label focuses the input, and
screen readers read "Email, edit text". Tests use `getByLabelText('Email')`, which only works because
of this link. IDs are unique per page (`signup-email`, `reset-email`) since two inputs can't share an id.

### `aria-describedby` for hints
The hint "At least 8 characters" is tied to its input, so it's read after the label.

### HTML validation attributes
`required`, `type="email"`, `minLength`, `pattern="[A-Za-z0-9_]{3,20}"`: the browser blocks obviously
wrong input before any request. They match the server's Zod rules, but are only a convenience: the
server validates again.

### `autoComplete` values
`current-password` vs `new-password` tell password managers whether to fill a saved password or offer
to generate one; `one-time-code` lets phones offer the code from the email/SMS.

### Spreading props
`Field` takes all normal input props plus `label`/`hint`, pulls those two out
(`const { label, hint, ...input } = props`) and spreads the rest onto `<input {...input}>`.

## Block by block
- **LoginPage**: after success, `navigate(from, { replace: true })` where `from` was set by
  `RequireAuth`. `replace`: Back doesn't return to the login form. On `EMAIL_NOT_VERIFIED`, go to the
  code screen with the email prefilled (tested).
- **SignupPage**: one state object for four fields; `set('name')` returns a change handler for that
  key (a function returning a function). On 201 → `/verify?email=...`.
- **VerifyEmailPage**: email from the query string; code input strips non-digits as you type.
  Success logs you in (`verifyEmail` stores the session) and goes to `/`. "Send a new code" shows a
  neutral message ("If that account needs verifying...") matching the server's anti-enumeration
  wording.
- **ForgotPasswordPage**: the server answers 200 whether or not the email exists (no account
  enumeration), so the page always moves on to the reset form.
- **ResetPasswordPage**: on success, explains that every session was logged out (the server revokes
  all refresh tokens) and links to login.

*Remove the `EMAIL_NOT_VERIFIED` redirect and:* an unverified user sees an error with no obvious way
to finish signing up.
