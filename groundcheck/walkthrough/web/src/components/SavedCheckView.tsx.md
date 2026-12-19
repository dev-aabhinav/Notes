# `web/src/components/SavedCheckView.tsx`

Loads `GET /checks/{id}` in the browser and renders it with `ReportView`.
- **`useEffect` with a `cancelled` flag**: if the user navigates away before the reply arrives, the late reply is ignored instead of updating an unmounted component.
- **Three states**: loading ("Loading the saved check…", `aria-live` so screen readers hear it), error (not found → "does not exist or has expired; saved checks are kept for 30 days"), done.
- **Old reports**: saved reports are returned as stored, so the type is asserted (`as unknown as CheckReport`). A report saved by an older version could lack a newer field; that is documented in ADR 0033.


## M9 change
An `unavailable` error, meaning the deployment has no API, shows "Saved checks are not available on this site" with `NoApiNotice`, instead of a generic error. A share link opened on the $0 site therefore explains itself.
