# `eval/dashboard.py` and `web/src/Evaluation.tsx`

Takes the newest result files and writes `web/src/evaluation.json`. The page shows it.

**Why not let the service read the results?** They contain the true causes. The agent must not have the answers anywhere near it. So the numbers are built into the page, and the container has no `eval/` folder.

**`test_the_page_shows_the_newest_results`** calculates the file again and compares. *Without it*, the page could show old numbers after a new run, and nobody would notice.

**"not measured yet"** appears wherever a number is missing. `share()` cannot show a 0 by mistake, because a missing group is `undefined` and not 0.
