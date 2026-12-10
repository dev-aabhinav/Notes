# `web/components/RedeemInvite.tsx`

Shown in the studio until the account can upload. A single input:
`POST /api/invites/redeem {code}`. On success it calls `onRedeemed()`, a
callback prop from the studio page that reloads `/api/me`, which now says
`canUpload: true`, so the page swaps this form for the uploader.

**React concept: lifting state up / callback props.** The child does not know
what "redeemed" should do; the parent passes a function. Data flows down as
props; events flow up as callbacks.

The text explains why uploads are invite-only (so the public demo does not
become free video hosting: ADR 0019). `font-mono uppercase` only changes how
the code looks while typing. The real forgiveness is on the server:
`handleRedeemInvite` does `strings.ToUpper(strings.TrimSpace(code))`, so
" abcd1234 " pasted with spaces in lower case still works.
