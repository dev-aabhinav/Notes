# Small root config files

These are tiny, so they share one walkthrough.

## `.gitignore`

Tells git which files never to commit.

| Pattern | Why |
|---|---|
| `node_modules/` | installed packages: huge and reproducible from the lockfile |
| `dist/`, `build/`, `coverage/`, `*.tsbuildinfo` | generated output |
| `.env`, `.env.*` but `!.env.example` | **secrets never enter git**; the `!` re-includes the example templates |
| `*.log`, `.DS_Store`, `.vscode/`, `.idea/` | logs, macOS and editor clutter |
| `playwright-report/`, `test-results/`, `bench/tmp/` | test/benchmark scratch output; final benchmark results in `bench/results/` *are* committed |

Lesson from the old repo at this address: it had committed `.env` files with real keys. Once a
secret is pushed, deleting the file doesn't remove it from history, so the only fix is to rotate the key.

## `.editorconfig`

Editor-neutral settings: UTF-8, LF line endings (avoid Windows CRLF diffs), 2-space indent,
final newline, trim trailing spaces (except Markdown, where two trailing spaces mean a line break).

## `.nvmrc`

Just `22`. `nvm use` and GitHub Actions read it to pick the Node version.

## `.prettierrc.json` / `.prettierignore`

Prettier formats code automatically: single quotes, semicolons, trailing commas (cleaner diffs when
adding items), 100-character lines. Ignores build output, the lockfile and benchmark results
(raw output must stay byte-for-byte as recorded).

## `LICENSE`

MIT: anyone may use, copy and modify the code if they keep the copyright notice; no warranty.
Copyright holder: Abhinav Tiwari.
