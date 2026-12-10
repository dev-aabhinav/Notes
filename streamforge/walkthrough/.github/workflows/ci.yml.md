# `.github/workflows/ci.yml`

## What it is for
**Continuous integration**: on every push to `main` and every pull request,
GitHub runs this file on a fresh Ubuntu machine. If any step fails, the commit
gets a red cross. Analogy: a quality inspector who checks every reel that
leaves the editing room. (ADR 0017.)

## GitHub Actions basics (first appearance)
- A **workflow** (this file) has **jobs**; jobs run in parallel on separate
  machines; each job has **steps** that run in order.
- `uses: owner/action@v4` runs a reusable action; `run:` runs a shell command.
- `on:` = triggers.

## Block by block
```yaml
permissions:
  contents: read
```
The automatic `GITHUB_TOKEN` can only read the repo. Least privilege: a
compromised third-party action cannot push code. *If removed:* the token gets
the repository's default permissions, which may include write.

### Job `go`
1. `actions/checkout@v4`: clone the commit.
2. `actions/setup-go@v5` with `go-version-file: go.mod`: same Go version as
   local; one source of truth.
3. **Format check**: `gofmt -l api worker pkg` lists unformatted files; `test -z`
   fails if the list is non-empty. Only our Go folders are listed so a local
   `web/node_modules` can never confuse it.
4. `go build ./...`: everything compiles. `./...` = this folder and all
   subfolders (except separate modules like `web/`).
5. `go vet ./...`: the compiler's bug-finder (e.g. wrong `Printf` arguments).
6. `golangci-lint`: runs a set of linters (errcheck, staticcheck, unused, ...).
   This is why `server.go` writes `_ = json.NewEncoder(w).Encode(...)`.
7. `go test -race -count=1 ./...`: `-race` instruments memory accesses to
   detect **data races** (two goroutines touching the same variable without
   synchronisation). Essential once workers are concurrent (M3). `-count=1`
   disables cached test results so every run really runs.

### Job `web`
- `defaults.run.working-directory: web`: every `run` step runs inside `web/`.
- `setup-node` with `cache: npm`: caches the npm download cache keyed on
  `package-lock.json`, so installs are faster on later runs.
- `npm ci`: installs **exactly** what `package-lock.json` says (and fails if
  `package.json` and the lock disagree). Unlike `npm install`, it never updates
  the lock file. Reproducible builds.
- `npm run lint` (ESLint), `npm run typecheck` (`tsc --noEmit`: type errors
  only, no output files), `npm run build` (production Next.js build).

## Result in M0
First run on commit `28b6dcd`: both jobs green.

## M1 changes: service containers
```yaml
services:
  postgres: { image: postgres:17-alpine, env: {...}, ports: ["5432:5432"], options: --health-cmd "pg_isready ..." }
  redis:    { image: redis:7.4-alpine, ports: ["6379:6379"], options: --health-cmd "redis-cli ping" }
env:
  TEST_DATABASE_URL: postgres://streamforge:streamforge@localhost:5432/streamforge?sslmode=disable
  TEST_REDIS_URL: redis://localhost:6379/0
```
- **Service containers** start next to the job; ports are mapped to the runner,
  so tests reach them at `localhost`.
- `--health-*` options: GitHub waits until the health command passes before
  running steps, so tests never start against a booting database.
- `env:` at job level makes the variables visible to every step: the
  integration tests run in CI instead of skipping.
- `>-` in YAML: a folded block; the lines are joined with spaces into one
  string.

## M2 changes
- **MinIO in the Go job.** GitHub service containers cannot be given a
  command, and MinIO needs `server /data`, so a step runs it with
  `docker run -d ...`, then polls `http://localhost:9000/minio/health/ready`
  once a second for up to 30 s (printing MinIO's logs and failing if it never
  becomes ready). `TEST_S3_*` variables point the storage tests at it, so
  they run in CI instead of being skipped.
- **`npm test`** in the web job runs the Vitest unit tests.

## M3 changes
An "Install FFmpeg" step (`apt-get install --no-install-recommends ffmpeg`)
in the Go job, so the probe and pipeline tests run instead of skipping.
`--no-install-recommends` skips optional extras and keeps the step quick.
