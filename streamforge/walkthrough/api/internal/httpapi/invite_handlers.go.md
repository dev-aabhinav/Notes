# `api/internal/httpapi/invite_handlers.go`

## `handleRedeemInvite` (logged-in users)
- If the user can already upload, return 200 **without** touching the code:
  re-submitting a form should not burn a slot of someone's code.
- `strings.ToUpper(strings.TrimSpace(code))`: forgiving for codes typed by hand
  or pasted with a trailing space. Codes are generated upper-case.
- `ErrInviteInvalid` and `ErrAlreadyRedeemed` both become the same
  `400 invalid_invite`: nobody learns whether a code exists.

## `handleCreateInvite` (admins)
- Zero means "not provided" (Go's zero value for `int`), so defaults apply:
  1 use, 7 days. Bounds: 1-1000 uses, 1-720 hours.
- `time.Duration(req.ExpiresInHours) * time.Hour`: an `int` must be converted to
  `Duration` before multiplying. **Go concept: no implicit numeric conversions.**
- Code from `auth.NewInviteCode()` (128 random bits). A collision would hit the
  primary key; at 128 bits that is not a realistic event, so it is a 500.

## `handleListInvites`, `handleRevokeInvite`
`chi.URLParam(r, "code")` reads `{code}` from the path. Revoke returns 204, or
404 if there is no active code with that value.
