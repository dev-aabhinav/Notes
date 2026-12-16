# `web/src/lib/data.ts`: typed access to the generated data files

- `import evaluationJson from "@/data/evaluation.json"`: Next bundles JSON at build time; there is no fetch at run time.
- Interfaces (`Interval`, `Table`, `Bin`, `Evaluation`, `Example`, `Gallery`) document the JSON's shape. `as unknown as Evaluation` asserts that shape **once, here**. TypeScript cannot check a JSON file against an interface; the Python test (`test_web_data.py`) and the component test that renders a real gallery report are the actual guards.
- `findExample(id)` is used by the example pages and by the form's "Try an example".
- `repoLink(path, commit)` links to the run folder **at the commit that produced it**, so a link still shows the right file after later changes.
