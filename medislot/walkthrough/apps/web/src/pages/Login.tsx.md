# `apps/web/src/pages/Login.tsx`

- Validates with `loginRequestSchema` (email format, password non-empty) before sending.
- `e.preventDefault()`: stop the browser's own full-page form post; we send JSON.
- `noValidate` on the form: use our messages, not the browser's popups.
- On success → back to where `RequireRole` sent you from (`location.state.from`) or your role's home.
- Errors (wrong password, 429 "wait N seconds") shown in an `Alert`.
- **Demo account buttons** fill the form for a patient, doctor and clinic admin
  (fake seeded accounts, password `demo-password`). They only fill the form,
  you still press Log in.
- `autoComplete="email"` / `"current-password"`: password managers work.
