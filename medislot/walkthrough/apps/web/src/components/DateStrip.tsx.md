# `apps/web/src/components/DateStrip.tsx`

A row of day buttons (`formatDay` labels). Scrolls sideways on phones
(`overflow-x-auto`, `shrink-0`) instead of wrapping into many rows.
`role="group"` + `aria-label="Choose a day"`, and `aria-pressed` on the chosen
day, so screen readers know which one is selected. The parent owns the value
(a "controlled" component): it passes `value` and `onChange`.
