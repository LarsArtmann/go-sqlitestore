# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Release dates match the git tag dates (`git for-each-ref refs/tags`).

## [Unreleased]

### Added

- `toolchain-pin` guard: a buildflow `check_scripts` step
  (`check-script-toolchain-pin`) fails the gate when go.mod loses its
  `toolchain` directive or drops below go1.27.4 (GO-2026-6859 remediation),
  so strips trip the build instead of rotting silently.
- `skip_steps: [go-mod-normalize]` in `.buildflow.yml`: the buildflow
  normalize step strips deliberate `toolchain` directives
  (`StripToolchain: true` in BuildFlow tools/gomod/module_2.go:180, proven
  by repro 2026-12-09), so it is skipped until a per-repo opt-out exists
  upstream.

### Fixed

- `toolchain go1.27.4` restored after `go-mod-normalize --fix` stripped it
  silently from the working tree (committed as 0bf2914, 2026-11-22; actor
  proven by repro 2026-12-09 — the earlier out-of-band-`go get` attribution
  is disproven) — the pin is the consumer remediation for GO-2026-6859; the
  released v0.1.2 tag was never affected.

## [0.1.2] - 2026-11-22

### Added

- Direct tests for the write-lock primitives (`WithWriteLock`, `WriteLock`),
  the `IsBusy` positive path (a real SQLITE_BUSY reproduced with a
  contending writer and `busy_timeout=0`), `TableExists`, `TruncateSQL`,
  and `IsDuplicateColumnError` — every exported symbol now has test
  evidence; suite passes `go test -race -count=1 ./...`.
- Documentation set: `AGENTS.md`, `FEATURES.md`, `ROADMAP.md`,
  `TODO_LIST.md`; README gained an installation section and a
  compile-checked usage example.
- Curated `.golangci.yml` (seeded, then generated via buildflow
  `golangci-lint-auto-configure`) and the buildflow pre-commit hook.

### Changed

- Documentation truth pass: removed the stale `GOEXPERIMENT=jsonv2` test
  flag from README.md and AGENTS.md (the jsonv2 experiment went stable in
  Go 1.27), refreshed CONTRIBUTING.md to name buildflow as the canonical
  quality gate, corrected SECURITY.md (v0.1.1 is the current supported
  release; vulnerability scanning is local govulncheck + Dependabot, not
  CI), and updated AGENTS.md's documentation-set note now that
  `docs/status/` exists.
- Split `engine.go` (443 lines) into `engine.go` (connection core, 246
  lines), `dsn.go` (DSN + PRAGMA builders, 74), and `write.go` (write
  path, busy retry, `IsBusy`, 140); split the test suite into
  `sqlitestore_test.go` + `migrations_test.go`. No API change — package,
  exports, and behavior are identical; the full buildflow quality gate now
  exits 0.
- Resolved all 15 golangci-lint warnings: every returned error is now
  wrapped via `go-error-family` per the package convention
  (`sqlitestore.close`, `sqlitestore.exec_write`,
  `sqlitestore.table_exists`, `sqlitestore.column_exists`; wrapping
  preserves `IsBusy`/`errors.AsType` detection through `Unwrap`), magic
  numbers became documented constants (`minPoolConns`, `maxPoolConns`,
  `debugSQLMaxLen`, `primaryResultCodeMask`), migration ordering clones
  via `slices.Clone`, and tests use package-level error sentinels plus
  `t.Parallel()`.

### Security

- Pinned `toolchain go1.27.4` in go.mod, closing GO-2026-6859 (net/http
  MaxBytesReader header race) for builds of this module: with
  `GOTOOLCHAIN=auto` (the default), Go now builds sqlitestore with the
  fixed toolchain.

### Fixed

- Corrected this changelog's own history: v0.1.1 named a
  `WithMaxConnections` option that never existed (the option is
  `WithMaxOpenConns`, shipped in v0.1.0; v0.1.1's change was the internal
  idle-connection cap), the v0.1.0 date now matches its tag (2026-09-22,
  not 2026-10-10), and a template-placeholder duplicate
  `[0.1.0] - 2026-01-01` entry was removed.

## [0.1.1] - 2026-10-14

### Added

- **Idle-connection cap**: `SetMaxIdleConns(maxConns)` now rides the
  connection-pool configuration so long-lived hosts stop holding one pooled
  handle per historical concurrency spike (closing and re-opening pooled
  SQLite connections costs a fresh page-cache warmup per connection).
- Repository scaffolding (LICENSE, CONTRIBUTING, SECURITY.md, dependabot,
  dprint config) from the LarsArtmann template generation.

## [0.1.0] - 2026-09-22

### Added

- Initial release: the shared SQLite engine core — connection setup with
  DSN/PRAGMA configuration (`Open`/`OpenDB`/`New`, `WithBusyTimeout`,
  `WithMaxOpenConns`), WAL mode, 3s busy timeout, membership-based
  migrations runner (`RunMigrations`, `AddColumnIfNotExists`,
  `TableExists`, `ColumnExists`), write mutex + SQLITE_BUSY retry
  (`ExecWrite`, `WithWriteLock`), and the purge helper (`PurgeByExpiry`).
