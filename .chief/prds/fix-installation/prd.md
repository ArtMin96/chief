# PRD: Rebrand Repository References to ArtMin96/chief

## Introduction

Chief is a forked project originally from `ArtMin96/chief`. The original repo owner (`ArtMin96`) is hardcoded throughout the codebase — in Go module paths, import statements, install scripts, self-update logic, GoReleaser config, Homebrew formula, and documentation. This causes the fork to still pull binaries, check updates, and reference the original upstream repo instead of `ArtMin96/chief`.

This PRD covers replacing **all** references from `ArtMin96/chief` (and `ArtMin96/chief`) to `ArtMin96/chief` so the fork is fully self-contained.

## Goals

- All installation methods download binaries from `github.com/ArtMin96/chief`
- Self-update (`chief update`) checks and downloads from `ArtMin96/chief` releases
- Go module path resolves to `github.com/ArtMin96/chief`
- All documentation, configs, and scripts reference the correct fork
- No remaining references to `ArtMin96` anywhere in the codebase

## User Stories

### US-001: Update Go module path
**Priority:** 1
**Description:** As a developer, I need the Go module path to match my fork so that `go install` and import resolution work correctly.

**Acceptance Criteria:**
- [ ] `go.mod` module path changed from `github.com/ArtMin96/chief` to `github.com/ArtMin96/chief`
- [ ] All Go import statements across the codebase updated to use `github.com/ArtMin96/chief/...`
- [ ] `go build ./...` succeeds with no errors
- [ ] `go test ./...` passes

### US-002: Update install script
**Priority:** 2
**Description:** As a user, I want `install.sh` to download binaries from the correct fork so that I get my version when installing.

**Acceptance Criteria:**
- [ ] `install.sh` line 36: `GITHUB_REPO` changed from `"ArtMin96/chief"` to `"ArtMin96/chief"`
- [ ] Comment on line 3 updated to reference `https://github.com/ArtMin96/chief`
- [ ] Script still correctly resolves latest release, downloads binary, verifies checksum, and installs

### US-003: Update self-update mechanism
**Priority:** 3
**Description:** As a user, I want `chief update` to check for new releases on my fork, not the original repo.

**Acceptance Criteria:**
- [ ] `internal/update/update.go` `defaultReleasesURL` changed from `ArtMin96/chief` to `ArtMin96/chief`
- [ ] `chief update` checks `https://api.github.com/repos/ArtMin96/chief/releases/latest`
- [ ] Existing tests in `internal/update/update_test.go` still pass
- [ ] `go test ./...` passes

### US-004: Update GoReleaser config
**Priority:** 4
**Description:** As a developer, I need GoReleaser to publish releases and push the Homebrew formula to my repos.

**Acceptance Criteria:**
- [ ] `.goreleaser.yaml` line 86: `owner` changed from `ArtMin96` to `ArtMin96`
- [ ] Homebrew tap repository name remains `homebrew-chief` (under new owner)
- [ ] `goreleaser check` passes (config is valid)

### US-005: Update Homebrew formula
**Priority:** 5
**Description:** As a developer, I need the Homebrew formula to reference my fork's releases so that `brew install` works if I set up a tap.

**Acceptance Criteria:**
- [ ] All URLs in `Formula/chief.rb` changed from `ArtMin96/chief` to `ArtMin96/chief`
- [ ] All comments referencing `ArtMin96` updated
- [ ] Homepage URL points to `https://github.com/ArtMin96/chief`

### US-006: Update documentation
**Priority:** 6
**Description:** As a user reading docs, I want all links, commands, and references to point to the correct fork.

**Acceptance Criteria:**
- [ ] `README.md` — all GitHub links, Homebrew commands, and image URLs updated
- [ ] `docs/guide/installation.md` — all install commands, curl URLs, and clone URLs updated
- [ ] `docs/guide/quick-start.md` — brew install, curl install, and git clone commands updated
- [ ] `docs/troubleshooting/common-issues.md` — GitHub Issues link updated
- [ ] `docs/troubleshooting/faq.md` — all GitHub links updated
- [ ] `docs/concepts/how-it-works.md` — blog post link updated if applicable
- [ ] `docs/index.md` — GitHub link updated
- [ ] `docs/.vitepress/config.ts` — GitHub nav and social links updated
- [ ] `docs/.vitepress/theme/components/Hero.vue` — install command, GitHub link, terminal animation updated
- [ ] `docs/.vitepress/theme/components/Footer.vue` — GitHub link updated
- [ ] No remaining references to `ArtMin96` in any doc file

### US-007: Update remaining references
**Priority:** 7
**Description:** As a developer, I want zero leftover references to the original repo anywhere in the codebase.

**Acceptance Criteria:**
- [ ] `CHIEF_TUI_SPEC.md` — `go install` command updated
- [ ] `.chief/prds/website-docs/prd.md` — references updated
- [ ] `Makefile` — comment URL updated
- [ ] `ralph/` directory references updated (or left as historical if appropriate)
- [ ] Running `grep -r "ArtMin96" .` returns zero results (excluding `.git/` and any vendored dependencies)
- [ ] `go build ./...` succeeds
- [ ] `go test ./...` passes

## Functional Requirements

- FR-1: Replace Go module path `github.com/ArtMin96/chief` with `github.com/ArtMin96/chief` in `go.mod`
- FR-2: Replace all Go import paths `github.com/ArtMin96/chief/` with `github.com/ArtMin96/chief/` in all `.go` files
- FR-3: Replace `GITHUB_REPO="ArtMin96/chief"` with `GITHUB_REPO="ArtMin96/chief"` in `install.sh`
- FR-4: Replace `defaultReleasesURL` to point to `ArtMin96/chief` in `internal/update/update.go`
- FR-5: Replace `owner: ArtMin96` with `owner: ArtMin96` in `.goreleaser.yaml`
- FR-6: Replace all `ArtMin96` references in `Formula/chief.rb` with `ArtMin96`
- FR-7: Replace all `ArtMin96` references in documentation files under `docs/`, `README.md`, and spec files
- FR-8: Ensure case-insensitive replacement covers both `ArtMin96` and `ArtMin96` variants

## Non-Goals

- No changes to Chief's functionality or behavior — this is purely a reference/branding change
- No new installation methods
- No changes to the build process beyond updating paths
- No changes to the `ralph/` historical progress files (these are build logs, not functional code) — update only if they contain paths that affect builds

## Technical Considerations

- **Go module rename**: Changing `go.mod` module path requires updating every `.go` file that imports internal packages. Use `sed` or a similar bulk-replace tool.
- **Case sensitivity**: GitHub URLs are case-insensitive for org names, but Go import paths are case-sensitive. The module path should use `ArtMin96` exactly as it appears on GitHub.
- **GoReleaser**: After updating `.goreleaser.yaml`, the user must have a `HOMEBREW_TAP_GITHUB_TOKEN` with access to `ArtMin96/homebrew-chief` for tap pushes to work.
- **GitHub releases**: The fork must have GitHub releases published for `install.sh` and `chief update` to work. Use `goreleaser release` or create releases manually.

## Success Metrics

- `grep -ri "ArtMin96" . --include='*.go' --include='*.sh' --include='*.yaml' --include='*.rb' --include='*.md' --include='*.ts' --include='*.vue'` returns zero results
- `go build ./...` compiles successfully
- `go test ./...` passes all tests
- `install.sh` fetches from `https://api.github.com/repos/ArtMin96/chief/releases/latest`

## Open Questions

- Should the `ralph/` directory (historical build logs) be updated, or left as-is since it's not functional code?
- Does `ArtMin96` have a `homebrew-chief` tap repo set up, or should Homebrew tap publishing be disabled in GoReleaser for now?
- Is the blog post link in `docs/concepts/how-it-works.md` (`ArtMin96.com/blog/...`) still relevant, or should it be removed/replaced?
