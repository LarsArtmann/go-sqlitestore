# Roadmap

> Long-term direction and raw ideas. Items here are NOT actionable tasks.
> When an idea is refined into bounded work, it moves to TODO_LIST.md.

## Theme 1: Stay invisible

The engine core succeeds when consumers forget it exists. Direction: keep
the API surface minimal, the concurrency contract sharp, and the zero-domain-
types rule absolute.

Raw ideas:

- **v1.0 stability commitment** once BuildFlow and go-cqrs-lite usage
  settles — freeze the option set and the `ExecWrite`/`WithWriteLock`
  contract.
- **Benchmark suite** pinning the performance folklore: pool-sizing default
  (`max(4, min(NumCPU, 8))`), the idle-conn cap ("visible re-open churn"
  under multi-reader fan-out), and the 3s busy-timeout / 3× retry budget.
  Today these numbers are reasoned in comments, not measured.

## Theme 2: Maintenance plumbing

Raw ideas:

- **CI beyond dependabot**: a workflow running the buildflow gate (or at
  minimum `go test -race` + lint) so regressions surface in PRs, not in
  consumer repos.
- **VACUUM / incremental-vacuum helper**: `auto_vacuum=INCREMENTAL` is
  already set in the DSN, but nothing ever issues the `PRAGMA
  incremental_vacuum` that actually reclaims space. Demand-gated on a
  consumer's database actually growing.
- **Backup / snapshot helper** around SQLite's backup API for consumers
  that need point-in-time copies. Demand-gated.
- **Citation-accuracy gate upstream (repo: docs-gates)**: a docs-gates mode
  that re-verifies `file:line` citations resolve to their claimed target
  (existence ≠ accuracy — FEATURES.md citations were re-pinned by hand
  2026-11-22 and re-verified 2026-12-09).
- **`strip_toolchain` tool option upstream (repo: BuildFlow)**: per-repo
  opt-out so `go-mod-normalize` stops deleting deliberate `toolchain` pins;
  explore the `tool_options`/`respect_patch_floor` config mechanics. Only
  worth building if the upstream issue lands — until then the
  `.buildflow.yml` skip + the pin guard hold this repo.
- **Fleet one-pager on toolchain pins**: the real mechanism story
  (normalize policy vs remediation pins) in one owner-taste document.
- **check_scripts fleet ledger**: which repos carry which guards — probably
  a table in the SKILLS buildflow skill, not per-repo docs.
- **Guard floor ↔ SECURITY.md single-source**: mechanical sync between the
  guard's required floor and SECURITY.md vs documented convention
  (documentation probably wins).
- **Guard-script portability**: `check-toolchain-pin.sh` assumes a root
  go.mod; multi-module repos need a per-module story before adoption there.
- **docs-gates upstream nits**: the "directives already canonical" plan
  message that can precede a strip (fold into the BuildFlow#144 thread).

## Open questions

- Do any consumers need a shared-cache or read-only connection mode
  (`mode=ro` DSN), or would that just widen the surface for no real user?
