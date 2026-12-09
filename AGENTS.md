# AGENTS.md — go-sqlitestore

Shared SQLite engine core for the LarsArtmann tool fleet. Single Go package
(`sqlitestore`), extracted from BuildFlow so the mechanics stop being
duplicated. Consumers: BuildFlow (`modules/dbstore`), go-cqrs-lite (storage
helpers).

## The cardinal rule: zero application types

This package owns SQLite **mechanics only** — connection setup, migrations
runner, write serialization, purge helpers. It must never learn a consumer's
domain (no tool/pipeline/finding/cache types). Consumers own their schemas and
query surfaces. If a change smells like domain logic, it belongs in the
consumer repo, not here.

## Commands

```bash
# Test (jsonv2 went stable in Go 1.27 — no GOEXPERIMENT flag needed)
go test ./...

# Race detector (CONTRIBUTING.md)
go test ./... -race

# Quality gate — BuildFlow auto-detects everything except what the minimal
# .buildflow.yml declares (check_scripts only: the toolchain-pin guard).
# Delegate lint/format/tidy to buildflow, don't run the underlying tools
# by hand (see the buildflow skill).
buildflow                 # full quality gate
buildflow --build-mode fast   # ~30s iteration loop, skips tests
buildflow -s <tool> --format finding   # drill into one tool's findings
buildflow -s check-script-toolchain-pin   # the go.mod toolchain-pin guard

# Non-Go formatting (markdown/json/yaml) via dprint.json
dprint fmt
```

The findings gate fails when `error`-severity findings remain; the gate is
green as of 2026-12-09 — the known surviving warnings are the
go-structure-linter `internal/` suggestion (declined non-fix, single-
package lib), branching-flow "swap hazard" branding hints on the
identifier-typed helpers, and the golangci-lint-auto-configure gohumanize
recommendation (deliberate non-fix: gohumanize is a module plugin absent
from stock golangci-lint v2.15.0, and the trigger here is an INDIRECT
dustin/go-humanize require via modernc.org/sqlite → libc — this package
has no humanize-able formatting surface; upstream candidate: the SDK's
go.mod scanner counts indirect requires, detector.go processGoModLine).
Read the summary, not just the exit code.
`reports/` is buildflow's artifact dir — gitignored, never commit it.

Go lint without buildflow: `golangci-lint run ./...` (CONTRIBUTING.md), but
prefer `buildflow -s golangci-lint` for the verify step and cache isolation.

## Layout

Flat, single package, no subpackages, and deliberately no `internal/`
(single-package library; the go-structure-linter's `internal/` suggestion
is a declined non-fix). All files stay under the 350-line file-size gate
(the 2026-11-17 split carved `engine.go` into three):

- `doc.go` — package documentation (keep in sync with README's description)
- `engine.go` — connection core: `DB` struct, `Open`/`OpenDB`/`New`, options
  and pool sizing, `HealthCheck`, `PurgeByExpiry`, `BusyRetryCount`,
  `SetDebugSQL`, `Close`
- `dsn.go` — `BuildDSN`/`BuildDSNWithBusyTimeout`, `EnableWAL`,
  `ApplyOptimizations` (every PRAGMA decision lives here)
- `write.go` — the write path: `ExecWrite` (mutex + SQLITE_BUSY retry),
  `WithWriteLock`/`WriteLock`, `IsBusy`, `TruncateSQL` (driver registration
  rides this file's modernc.org/sqlite import)
- `migrations.go` — `RunMigrations` + schema introspection helpers
  (`TableExists`, `ColumnExists`, `AddColumnIfNotExists`)
- `sqlitestore_test.go` + `migrations_test.go` + `suite_test.go` —
  Ginkgo/Gomega specs, split the same way

Non-Go files:

- `.buildflow.yml` — minimal, project-owned: registers `check_scripts` only
  (the toolchain-pin guard); everything else stays provider-auto-detected.
- `scripts/check-toolchain-pin.sh` — the guard script; step
  `check-script-toolchain-pin` fails the gate when go.mod loses its
  `toolchain` pin or drops below go1.27.4 (GO-2026-6859 floor; bump the
  `required` constant in the script AND SECURITY.md when the floor moves).

## Documentation set

Living docs follow the docs-health ownership model — each fact lives in
exactly one file: `FEATURES.md` (inventory + honest status), `TODO_LIST.md`
(open work only; done items move to CHANGELOG), `ROADMAP.md` (raw ideas),
`CHANGELOG.md` (append-only after release; dates must match git tag dates —
no template placeholders). CHANGELOG hygiene: user-facing changes accrue
under `[Unreleased]`; doc-only commits and status reports get no entry.
The docs-gates battery rides inside buildflow
(`docs-gates cadence .` fails hard when `TODO_LIST.md` is missing).
`docs/status/` is a STANDING corpus (decided 2026-12-09 by adoption: the
battery gates it, so it must stay): one report per meaningful session,
archived to `docs/status/archived/` once every item is resolved
(docs-health ANNOTATE, gates before the move). Before that decision the
corpus was one-off — the first report landed 2026-11-17; earlier reports
about this library lived in consumer repos (BuildFlow).

## Architecture invariants (don't break these casually)

### Concurrency contract

WAL mode = unlimited concurrent readers, single writer. The write-mutex +
retry policy is the product:

- **All writes must go through `ExecWrite`** (or `WithWriteLock`/`WriteLock`
  for multi-statement units) — never raw `db.ExecContext`. The mutex
  serializes goroutine-local contention; the retry loop (3 attempts,
  exponential backoff 100/200/400ms) handles SQLITE_BUSY/SQLITE_LOCKED from
  external processes.
- `DB()` exposes the raw handle **for reads only** — that asymmetry is
  deliberate and documented in the doc comments.
- Pool sizing: default `max(4, min(NumCPU, 8))`, and `SetMaxIdleConns` equals
  the open cap deliberately — reconnecting pooled SQLite connections costs a
  page-cache warmup (visible churn under BuildFlow's multi-reader fan-out).

### PRAGMAs ride the DSN, not one-shot Exec

Every pooled connection must inherit `_busy_timeout`, `_journal_mode=wal`,
`_synchronous=NORMAL`, etc. via the DSN. A one-time `PRAGMA` exec only
configures the connection that happened to run it. If you add a PRAGMA, add
it to `BuildDSNWithBusyTimeout` (and mirror in `EnableWAL`/
`ApplyOptimizations` where it must also hold at pool level).

### Migration semantics: membership, never max-version

`RunMigrations` applies any version NOT in `schema_migrations`, regardless of
numeric position. This supports one database shared by multiple consumers
(state migrates to v10, cache owns v11, either order works). Consequences:

- Append-only: **never modify, reorder, or remove existing migrations** —
  history is immutable.
- Migrations must be idempotent within themselves (`CREATE TABLE IF NOT
  EXISTS`, `AddColumnIfNotExists`) because the version record is written
  AFTER `Up` returns; a mid-migration crash re-applies it.
- `Open` deliberately does NOT run migrations — callers pass their own list.

### SQL identifier interpolation

`PurgeByExpiry` and `AddColumnIfNotExists` interpolate table/column names
into SQL (identifiers can't be bound as parameters). The contract is that
callers pass compile-time constants. Preserve that warning in docs if you
touch these.

## Conventions

- **Errors**: every error path wraps via `go-error-family` with an op code
  prefixed `sqlitestore.<op>` — `WrapInfrastructure` for setup/environment
  failures, `WrapTransient` for runtime/retryable ones.
- **Errors API**: `errors.AsType[*sqlite.Error]` (Go 1.26+ generic form),
  never legacy `errors.As`.
- **Logging**: `log/slog` at package level; Debug for per-statement/retry
  noise, Info for migration application, Warn for exhausted retries.
- **Driver**: `modernc.org/sqlite` (pure Go, no cgo), driver name `"sqlite"`.
  `write.go` imports it as named `sqlite` (error type) plus
  `sqlite3 ... /lib` (result-code constants); importing the package at all
  runs its init, which registers the driver — no separate blank import
  needed.
- **Go version**: go.mod says `go 1.27` plus a `toolchain go1.27.4` security
  pin (GO-2026-6859 consumer remediation — see Release); the jsonv2
  experiment went stable in go1.27, so no `GOEXPERIMENT` flag is needed for
  tests or builds.
- **Tests**: Ginkgo v2 + Gomega, external test package (`sqlitestore_test`),
  real on-disk databases in `GinkgoT().TempDir()` — no mocks, and the
  driver cannot be stubbed (unexported error fields), so contention specs
  reproduce a REAL SQLITE_BUSY with two connections and `busy_timeout=0`.
  Test behavior, not internals (e.g. migration tests assert via
  `schema_migrations` contents).
- **Style**: tabs in Go, 2-space in yml/json (`.editorconfig`); dprint owns
  non-Go formatting; `*.md` keeps trailing whitespace.

## Release

Versioned by git tag (`v0.1.0`–`v0.1.2`) + a `CHANGELOG.md` entry per
release (Keep-a-Changelog format, `## [x.y.z] - date` sections). Cut via the
go-release skill. Dependabot keeps go modules weekly (minor+patch grouped).
README's release badge uses `include_prereleases` deliberately (v.x is the
pre-release convention here) — keep badge and convention in sync when
either changes.

Pre-tag guard (v0.1.2 near-miss, 2026-11-22): something silently stripped
`toolchain go1.27.4` from the working-tree go.mod between edit and commit, and
`git add -A` happily staged the stripped state. Before ANY release commit:
review `git diff --cached` on the headline files; after tagging: verify the
TAGGED tree (`git show <tag>:go.mod` contains the pin), never the working
tree. Guard the tag+push behind an assertion chain if go.mod is the headline.

Standing pin guard (2026-12-09): the strip happened AGAIN, silently, in
commit 0bf2914 (2026-11-22) and lived 17 days — the release-time guard can't
catch strips between releases. `check-script-toolchain-pin` now fails the
gate whenever go.mod loses the pin or drops below go1.27.4. The actor is
still unidentified (out-of-band `go get`-class commands, per the 2026-11-22
root-cause analysis; minor-form `go get go@<minor>` removes `toolchain`
directives outright — see the go-ecosystem-upgrade skill).

## Repo quirks

- An auto-commit daemon commits working-tree changes with heuristic
  messages ("chore: auto-commit N changed file(s)") — don't be surprised by
  commits you didn't make, and verify critical work lands with `git status`.
- `.config/metadata.yaml` is project-tracking metadata (tags: `lib`) —
  managed externally, leave alone.
- The buildflow pre-commit hook is installed (`buildflow precommit
  install`, 2026-11-17); it runs the pre-commit mode gate and re-stages
  formatted files on commit.
- `.golangci.yml` is auto-configure-managed — prefer
  `buildflow -s golangci-lint-auto-configure --fix` over hand-curating it.
- No CI workflows beyond dependabot; quality enforcement is local buildflow
  plus the pre-commit hook.
- Known tool quirk (RESOLVED 2026-12-09): the govulncheck step used to
  report GO-2026-6859 (net/http, fixed in go1.27.4) while the machine's Go
  was 1.27.3. The system toolchain has since moved to go1.27.4 and
  govulncheck is clean; the go.mod pin STAYS — it is the remediation for
  consumers, and the `check-script-toolchain-pin` guard enforces it.
- Sandbox protocol for strip-style reproductions (works well, 2026-11-22):
  copy the repo to /tmp (`cp -a`), isolate with a scratch
  `XDG_CACHE_HOME`, and set `BUILDFLOW_NO_RESULT_CACHE=1` so cached step
  results can't mask the experiment.
