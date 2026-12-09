# Walkthrough: `.github/workflows/ci.yml`

## What it is for
**Analogy.** A strict inspector who, every time anyone changes the library, rebuilds it three ways
and runs every test before saying "OK". If one inspection fails, the change is marked red on GitHub.

**Technically.** GitHub Actions reads YAML files in `.github/workflows/`. Each file is a *workflow*
made of *jobs*; each job runs on a fresh virtual machine (a *runner*) and executes *steps*.

```mermaid
flowchart LR
    P[push to main / pull request] --> M{matrix}
    M --> R[release: -O3, tests]
    M --> A[asan: Debug + ASan/UBSan, tests]
    M --> T[tsan: Debug + TSan, tests]
    R & A & T --> G[green check on the commit]
```

## Line by line

- `name: ci`: the name shown in the GitHub "Actions" tab.
- `on: push: branches: [main]` and `pull_request:`: run on every push to `main` and every pull
  request. Pushes to other branches do not run CI (saves minutes; we work on `main`).
- `concurrency: group: ci-${{ github.ref }}` with `cancel-in-progress: true`: if you push twice
  quickly, the first run is cancelled because its result no longer matters.
- `permissions: contents: read`: the job's GitHub token can only read code. **Least privilege**: if a
  build script were ever malicious, it could not push or change settings. Deploy jobs (M10) will ask
  for more, separately.
- `runs-on: ubuntu-24.04`: pinned OS version (not `ubuntu-latest`) so an image upgrade does not
  silently change our compiler.
- `strategy.matrix.include`: three variants of the same job, each with its own `cmake_flags`.
  `${{ matrix.cmake_flags }}` is replaced by the variant's value.
- `fail-fast: false`: by default, one failing variant cancels the others. We turn that off so a
  single push tells us about every broken configuration at once.

### Steps
1. `actions/checkout@v4`: clones the repository onto the runner.
2. `apt-get install ninja-build libgtest-dev`: Ninja is a fast build tool; installing GoogleTest from
   Ubuntu means CMake's `find_package(GTest)` succeeds and we skip downloading it.
3. **Configure** with `-DCMAKE_CXX_FLAGS=-Werror`: any warning fails CI.
4. **Build**.
5. **Test**: `ctest --output-on-failure -j 4` runs tests in parallel and prints a failing test's
   output (otherwise you only see "Failed").
   - `ASAN_OPTIONS=detect_leaks=1:abort_on_error=1`: report memory leaks; abort (non-zero exit) on error.
   - `UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1`: show where UB happened and stop.
   - `TSAN_OPTIONS=halt_on_error=1:second_deadlock_stack=1`: stop at the first race; for lock-order
     problems print both stacks involved.

## What would break if...
- **No `-Werror`:** warnings pile up until a real one (e.g. comparing signed and unsigned page ids)
  hides among them.
- **No sanitizer jobs:** a use-after-free in the buffer pool might pass every normal test (the memory
  still holds the old bytes) and only fail in production.
- **`fail-fast` left on:** you fix ASan, push, then learn TSan was also broken: two round trips.

## Why CI never produces benchmark numbers
GitHub's runners are shared machines whose speed varies run to run. Benchmark numbers come only from
runs we do by hand, saved with machine specs (honesty rule).

## M8 changes: the `web` job
Node 22 with npm's cache keyed on `web/package-lock.json`; builds only `minidb_server` and `minidb_crashlab`
(Release, `-Werror`, no tests or benchmarks) because the end-to-end tests need them; then `npm ci` (exact lockfile
install), type-check, unit tests, production build, and Playwright with Chromium (`--with-deps` installs the
browser's system libraries on the runner).

## M10 note
Deploys live in a separate workflow (`deploy.yml`) that runs after this one succeeds on `main`.
