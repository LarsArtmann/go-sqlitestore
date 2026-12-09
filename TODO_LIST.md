# TODO List

> Short-term, actionable, bounded work items, verified against the actual
> code. For long-term vision and unrefined ideas, use ROADMAP.md. Items are
> ranked by impact. Status is verified, not assumed.

## Status legend

| Status           | Meaning                                                 |
| ---------------- | ------------------------------------------------------- |
| 🔴 `TODO`        | Not started. Needs doing.                               |
| 🟡 `IN_PROGRESS` | Actively being worked on.                               |
| 🔵 `BLOCKED`     | Cannot proceed; external dependency or decision needed. |
| 🟢 `DONE`        | Completed. Remove here, log in `CHANGELOG.md`.          |

## Open items

| # | Item                                                                                                                              | Status           | Notes                                                                                                                                                                                                                                                                      |
| - | --------------------------------------------------------------------------------------------------------------------------------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | (repo: BuildFlow) Mutation-verified regression test: `updateSingleModule` never strips a `toolchain` directive on a pinned module | 🔴 `TODO`        | Turns the docstring fix (BuildFlow 9b8ea1060) into an enforced contract; the silent strips of 2026-11-22 (0bf2914) and the 2026-12-09 re-pin show the hazard is live. Evidence: this repo's `check-script-toolchain-pin` guard + docs/status/ 2026-11-22_18-49 report §f-4 |
| 2 | LICENSE decision: proprietary vs pkg.go.dev docs visibility                                                                       | 🔴 `TODO` (user) | pkg.go.dev serves v0.1.2 but hides ALL documentation ("License: UNKNOWN"): the deliberate PROPRIETARY LICENSE forbids rendering. Keeping it means canonical docs live in README/local godoc only; the README pointer line rides this decision                              |
| 3 | Watch dependabot weekly gomod run pick up v0.1.2 for long-tail consumers                                                          | 🔴 `TODO`        | Direct consumers bumped manually 2026-11-22; fleet sweep 2026-12-09 found two stragglers still on v0.1.1: bank-sync, games/SEC (converge via dependabot)                                                                                                                   |
| 4 | (repo: BuildFlow) Split tools/gomod/update_1.go                                                                                   | 🔴 `TODO`        | Sits at exactly 350/350 lines after the trap-comment addition (2026-11-22); ANY next addition trips the audit                                                                                                                                                              |
| 5 | (repo: BuildFlow) Pre-commit hook fix-command assumes module-dir context; add a relative-path hint                                | 🔴 `TODO`        | verify-then-file per verify-before-filing; the 2026-11-22 session's §d-8 cost two cycles on it. Low                                                                                                                                                                        |
