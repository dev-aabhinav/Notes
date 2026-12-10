# `web/components/charts/RetentionChart.tsx`

## What this file is for (plain English first)
How much of the audience was still in their seats at each point of the
film: 100% at the start, then the line falls as people leave.

## Concepts introduced here
- **Line for a continuous curve**: one 2 px line over the video's length.
- **Crosshair tooltip**: hovering anywhere snaps to the nearest 5% part; a
  vertical rule and a dot (with a 2 px ring in the background colour) mark it.
- **Caveat on the chart**: how many sessions the curve is based on ("From 3
  watch sessions") so a curve from 3 people isn't read like one from
  30,000.
- **Empty state instead of a fake curve**: "No watch sessions yet."

## Block by block
`retentionPercent`; `at(i)` turns a bucket into a time in the video when
the duration is known; `x()` puts each point mid-bucket; `path`; `onMove`
maps the pointer to a bucket; 0/25/50/75/100% grid; Start/Middle/End axis
labels.

## What would break if removed
Creators couldn't see where viewers drop off.
