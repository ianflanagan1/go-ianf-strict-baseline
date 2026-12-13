# go-ianf-strict-baseline

See README.md. `devbox run -- task check` runs everything, and must pass before finishing a change.

@BASELINE.md

- Go, golangci-lint and Task come from the project's devbox. Run one-off commands as `devbox run -- go …` rather than installing Go.
- After changing `internal/core/rulebook/rulebook.go`, run `devbox run -- task rulebook-coverage`, then `check`.
- The modules under `testdata` break the rules on purpose, for the conformance and analyzer tests.
- `docs/analyzers-and-verify-steps-to-build.md` lists every analyzer and `verify` step the baseline still needs. When a clause needs one the baseline doesn't have, or a requirement for a planned one arrives or changes, add or change its entry in the same change, in the form the file gives, and don't build the check in that change. Build one check to a session, test-first, and delete its entry in the change that adds it. The tests in `internal/core/rulebook/checkstobuild_test.go` fail on an entry that is incomplete, that names a clause the listing lacks or covers in full, or that names a check that exists.

## Being phased out

The Go preset, `~/projects/go/presets/ianf-strict-2`, replaces the go-ianf-strict baseline, and this repository goes with it. Take any idea worth keeping into a repository on the preset, then delete this one. code-rulebook's `coupled-registry.toml` names the go-ianf-strict repositories, so update its groups when they go. It stays on the old task layout, outside the agent worktree pool; don't add it to `~/projects/go/shared.go.work`, since go-ianf-strict-ports' v0.2.0 tag declares the module path `go-ports`, which breaks the preset's analyzers for every project in the workspace.
