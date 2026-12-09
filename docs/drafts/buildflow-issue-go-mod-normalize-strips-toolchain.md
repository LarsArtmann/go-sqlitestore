> [!NOTE]
> This filing was drafted by GLM-5.3-flash via Crush from an AI-run investigation, not at my request. When the failure traces to an external report, that source is linked in the body.
>
> - [ ] MANUALLY REVIEWED by `@Lars Artmann` at `[<date-time>]`

## Symptom

`go-mod-normalize --fix` silently deletes a deliberate `toolchain` directive from go.mod. Repos that pin on purpose lose the pin, the step reports success, and no finding names the deletion.

First seen as a release near-miss in go-sqlitestore (2026-11-22): `toolchain go1.27.4` — the GO-2026-6859 (net/http) remediation that consumers inherit — vanished from the working tree between the release commit and follow-up work. The stripped state was committed (0bf2914) and lived 17 days. The incident report blamed "an out-of-band `go get`-class command"; the repro below disproves that.

## Root cause (source)

BuildFlow tells the canonicalizer to strip the directive unconditionally:

```go
// BuildFlow tools/gomod/module_2.go:180 — still present at HEAD 03ea367
StripToolchain:     true,
```

inside the `gvafix.CanonicalizeGoMod(...)` call in `normalizeGoDirectiveFile`, unchanged since commit 87391c9a3 (2026-10-09). go-version-auto-configure executes it in both v0.2.6 and v0.2.7 (`pkg/fix/canonicalize.go`):

```go
// planCanonicalization
stripToolchain = hasToolchain && opts.StripToolchain
// stripToolchainDirective
toolchainDirectiveLine = regexp.MustCompile("(?m)^toolchain[ \t]+\S+[^\n]*\n?")
```

so any `^toolchain` line is regex-removed and atomically written back.

## Repro (2/2 — /tmp copy of go-sqlitestore, BUILDFLOW_NO_RESULT_CACHE=1)

    go mod edit -toolchain=go1.27.4
    buildflow -s go-mod-normalize --fix   # exit 0, no warning
    grep -c toolchain go.mod              # 0 — pin gone

`go-mod-tidy --fix` and `go-mod-update --fix` leave the pin alone (each tested with the pin re-restored between runs).

## What breaks

Five fleet repos carry deliberate pins today (ChastityAPI, audiblesync, go-sqlitestore, google-domain-detector, touchbase) — all exposed, and the strip is invisible in every run summary. go-sqlitestore got bitten twice (2026-11-22 and again in-gate on 2026-12-09) before the actor was proven.

## Workaround in place (go-sqlitestore, 2026-12-09)

- `.buildflow.yml`: `skip_steps: [go-mod-normalize]`
- `check_scripts` guard (`scripts/check-toolchain-pin.sh`) failing the gate when the pin is lost or drops below go1.27.4

Same escape hatch as #77: the only per-repo defense against a go-mod rewrite step is a full skip, which also forfeits the step's legitimate canonicalization.

## Request

**A per-repo `strip_toolchain` tool option for go-mod-normalize** (the `tool_options`/`respect_patch_floor` pattern already in the config), defaulting to current behavior — or pin-preserving semantics: strip only when the `go` directive is full-form, keep the pin when it deliberately exceeds it.

## To verify

- [ ] `buildflow -s go-mod-normalize --fix` on a pinned module leaves the pin intact
- [ ] detect-only mode reports no drift for a pin that deliberately exceeds the installed toolchain

💘 Generated with Crush

---

Filed as BuildFlow #144 on 2026-12-09 (body = this draft, verified landed with banner + unchecked review box intact).
