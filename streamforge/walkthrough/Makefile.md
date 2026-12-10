# `Makefile`

## What it is for
Short names for commands you would otherwise type in full (`make up` instead
of `docker compose -f deploy/docker-compose.yml --env-file .env up -d`).
Nothing in it is required; every target is a visible one-liner.

## Make basics (first appearance)
```make
target: prerequisites
	command        # must be indented with a TAB, not spaces
```
- `make up` first makes sure each prerequisite exists, then runs the commands.
- `COMPOSE = ...` defines a variable, used as `$(COMPOSE)`.
- `.PHONY: up down ...` declares these targets are commands, not files.
  *What breaks without it:* if a file called `test` ever existed, `make test`
  would say "up to date" and run nothing.

## The clever bit
```make
up: .env
	$(COMPOSE) up -d
.env:
	cp .env.example .env
```
`.env` is a real file target. `make up` checks whether `.env` exists; if not,
it runs the `.env` rule first (copying the template). If it exists, it is left
alone, so your edited `.env` is never overwritten.

## Targets
`up`, `down`, `logs` (infrastructure), `test` (Go tests with `-race`), `lint`
(`go vet` + golangci-lint), `web-check` (same checks as CI's web job), `api`,
`worker` (run with `go run`).

## M1 changes
```make
-include .env
export
```
- `include` reads `.env` as make variables (its `KEY=value` lines are valid
  make syntax); `export` passes all of them to the commands make runs. So
  `make test` sees `TEST_DATABASE_URL`, `make api` sees `DATABASE_URL`.
- The leading `-` means "no error if the file is missing". GNU make also tries
  to **rebuild included files** using any matching rule, so the `.env:` rule
  creates `.env` from the template automatically on the first `make` command.
- New target `migrate` (`go run ./api migrate`); `test` now uses `-count=1`.

## M2 note
No changes needed: `make test` already exports everything in `.env`, so
adding the `TEST_S3_*` lines to `.env` turns the storage tests on.
