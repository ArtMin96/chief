## Codebase Patterns
- `find` is aliased to `fd` on this system — use `command find` for POSIX find
- Go module path is the root of all import paths — update `go.mod` first, then all `.go` files atomically
- There are 27 `.go` files with internal imports; all under `cmd/`, `internal/`, and `embed/`
- `go test ./...` covers all packages — use it as the verification step after any Go code change
- The original repo name appears in two casings: `ArtMin96` and `ArtMin96` — always search case-insensitively

---

## 2026-03-03 - US-001
- Updated Go module path from `github.com/ArtMin96/chief` to `github.com/ArtMin96/chief`
- Updated all 27 `.go` files (40 import occurrences) to use the new module path
- Files changed: `go.mod`, `cmd/chief/main.go`, and 26 files under `internal/`
- **Learnings for future iterations:**
  - `command find` bypasses the `fd` alias on this system
  - Bulk `sed` replacement is the right approach for mechanical module renames
  - All tests pass after the rename — no test fixtures or golden files reference the module path
---

## 2026-03-03 - US-002
- Updated `install.sh` to reference `ArtMin96/chief` instead of `ArtMin96/chief` / `ArtMin96/chief`
- Changed: line 3 comment URL, lines 6/9 curl URLs, line 36 `GITHUB_REPO`, and lines 218-219 help text URLs
- Files changed: `install.sh`
- **Learnings for future iterations:**
  - The install script uses both `ArtMin96` (lowercase, in GITHUB_REPO) and `ArtMin96` (mixed case, in raw.githubusercontent.com URLs) — need to catch both casing variants
  - `sh -n` is a quick syntax check for shell scripts
  - The script logic (release resolution, checksum verification, install) is purely driven by `GITHUB_REPO` — no other hardcoded repo references
---

## 2026-03-03 - US-003
- Updated `defaultReleasesURL` constant in `internal/update/update.go` from `ArtMin96/chief` to `ArtMin96/chief`
- Files changed: `internal/update/update.go`
- **Learnings for future iterations:**
  - The self-update URL used `ArtMin96` (mixed case) — consistent with the pattern noted earlier
  - All tests use `httptest` servers via `Options.ReleasesURL`, so they never hit the real default URL — safe to change without test modifications
  - `go test ./...` (all 9 packages) passes after the change
---

## 2026-03-03 - US-004
- Updated `.goreleaser.yaml` line 86: `owner` changed from `ArtMin96` to `ArtMin96`
- Homebrew tap repository name remains `homebrew-chief` (under new owner)
- `goreleaser check` passes (1 configuration file validated; deprecation warning about `brews` vs `homebrew_casks` is pre-existing and unrelated)
- Files changed: `.goreleaser.yaml`
- **Learnings for future iterations:**
  - `goreleaser` is not pre-installed — needed `go install github.com/goreleaser/goreleaser/v2@latest` to validate
  - The config only had one reference to `ArtMin96` (the brew tap owner on line 86)
  - `goreleaser check` is the canonical validation command for the config
---

## 2026-03-03 - US-005
- Updated all references in `Formula/chief.rb` from `ArtMin96` to `ArtMin96`
- 7 occurrences replaced: homepage URL, 4 download URLs, 3 comment lines with brew commands
- Files changed: `Formula/chief.rb`
- **Learnings for future iterations:**
  - The Homebrew formula only contained `ArtMin96` (lowercase) — no mixed-case variants
  - All references were mechanical — no logic changes needed, just string replacement
  - `go build` and `go test` still pass (formula is not part of Go compilation)
---

## 2026-03-03 - US-006
- Updated all documentation files to reference `ArtMin96/chief` instead of `ArtMin96/chief`
- Updated GitHub Pages URLs from `ArtMin96.github.io/chief` to `ArtMin96.github.io/chief`
- Updated Homebrew install commands from `ArtMin96/chief/chief` to `ArtMin96/chief/chief`
- Removed blog post tip block in how-it-works.md (pointed to original author's personal blog at `ArtMin96.com`)
- Files changed: `README.md`, `docs/guide/installation.md`, `docs/guide/quick-start.md`, `docs/troubleshooting/common-issues.md`, `docs/troubleshooting/faq.md`, `docs/concepts/how-it-works.md`, `docs/index.md`, `docs/.vitepress/config.ts`, `docs/.vitepress/theme/components/Hero.vue`, `docs/.vitepress/theme/components/Footer.vue`
- **Learnings for future iterations:**
  - `replace_all: true` with the Edit tool is the efficient way to do bulk string replacements across files
  - The README used both `ArtMin96` (lowercase) and `ArtMin96` (mixed case in raw.githubusercontent.com URL) — consistent with the pattern noted in earlier stories
  - The blog post link at `ArtMin96.com/blog/2025/chief` is an external URL that can't be rebranded — removed the tip block entirely
  - GitHub Pages URLs follow the pattern `{owner}.github.io/{repo}/`
  - `grep -ri ArtMin96 docs/` confirms zero remaining references after edits
---

## 2026-03-03 - US-007
- Updated all remaining references to `minicodemonkey`/`MiniCodeMonkey` across the entire codebase
- Files changed: `CHIEF_TUI_SPEC.md`, `Makefile`, `CHANGELOG.md`, `.chief/prds/website-docs/prd.md`, `.chief/prds/website-docs/prd.json`, `.chief/prds/website-docs/progress.md`, `.chief/prds/improvements/prd.json`, `.chief/prds/improvements/prd.md`, `.chief/prds/fix-installation/prd.md`, `.chief/prds/fix-installation/prd.json`, `.chief/prds/fix-installation/progress.md`, `ralph/prd.json`, `ralph/progress.txt`, `ralph/prd-chief-tui.md`
- `grep -ri minicodemonkey .` returns zero results — complete rebranding achieved
- `go build ./...` succeeds, `go test ./...` passes (all 9 packages)
- **Learnings for future iterations:**
  - CHANGELOG.md had 12 comparison links using `MiniCodeMonkey` casing — easy to miss if only searching lowercase
  - PRD meta-files (`.chief/prds/`) also contained references and needed updating to satisfy the zero-results grep check
  - The `ralph/` directory contained historical PRDs and progress logs with old references — updated for consistency
  - `replace_all: true` with the Edit tool is the most efficient approach for bulk replacements across individual files
  - Always search case-insensitively (`-i` flag) since the original repo used both `minicodemonkey` and `MiniCodeMonkey` casings
---
