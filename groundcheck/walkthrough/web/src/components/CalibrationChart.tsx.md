# `web/src/components/CalibrationChart.tsx`: reliability diagram

**Analogy.** Checking whether the fact-checker's "I'm 80% sure" means right 8 times in 10.

**Technical.** The verifier's FEVER-test predictions are grouped into 10 bins by stated confidence. For each non-empty bin there is a dot at (mean stated confidence, share actually correct). The dashed diagonal is perfect calibration: above it the model is under-confident, below it over-confident. ECE (expected calibration error) is the count-weighted average distance from the diagonal: 0.195 [0.177, 0.214] for the default.

## Details
- **SVG with a fixed square `viewBox`**: both axes are probabilities, so equal scales matter. `viewBox` scales the drawing to its container without distortion.
- **The diagonal is a reference line**: 1.5px, dashed, in the secondary text colour (never a series colour). It is named in the caption below the chart instead of in-chart text, which collided with the dots in the first version.
- **Every dot has a `<title>`** (bin range, count, stated, right): a native tooltip.
- Next to it, the confusion matrix as a table (rows = correct label, columns = verifier), with the diagonal in bold.

## What it shows (FEVER test, default verifier)
- **Below about 0.5 stated confidence: under-confident.** For example, the 0.1–0.2 bin states 0.14 and is right 0.65 of the time.
- **Above about 0.7: over-confident.** The top bin states 0.98 and is right 0.80 of the time, and it holds most claims (1,580 of 2,000).

So the confidence values are rankings more than probabilities. That is one reason the UI flags low-score "supported" verdicts and never presents the score as "the chance this is true".
