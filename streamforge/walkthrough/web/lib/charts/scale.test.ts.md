# `web/lib/charts/scale.test.ts`

## What this file is for (plain English first)
Six small checks of the ruler maths (listed in `scale.ts.md`). The UTC test
matters most: it would fail on a machine set to a US time zone if
`shortDay` used local time.

## What would break if removed
Off-by-one dates and fractional view ticks could slip in unnoticed.
