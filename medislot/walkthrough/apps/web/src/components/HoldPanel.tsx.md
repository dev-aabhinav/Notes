# `apps/web/src/components/HoldPanel.tsx`

Shown while the patient holds a slot: the time, a live countdown
(`useCountdown`), **Confirm** and **Let it go**.

- Last minute turns red. `aria-live="off"` on the timer: announcing every
  second would be unbearable for screen-reader users.
- At 0 the panel switches to "Your hold ran out" with **Choose again**. The
  server agrees independently: after `expires_at` the slot is bookable by others
  and confirm returns 410.
- `confirmLabel` lets the same panel say something else if reused.

*Clinic analogy:* "I've pencilled you in for five minutes. Shall I write it in pen?"
