## Codebase Patterns
- `find` is aliased to `fd` on this system — use `command find` for POSIX find
- Go module path is the root of all import paths — update `go.mod` first, then all `.go` files atomically
- There are 27 `.go` files with internal imports; all under `cmd/`, `internal/`, and `embed/`
- `go test ./...` covers all packages — use it as the verification step after any Go code change

---

## 2026-03-03 - US-001
- Updated Go module path from `github.com/minicodemonkey/chief` to `github.com/ArtMin96/chief`
- Updated all 27 `.go` files (40 import occurrences) to use the new module path
- Files changed: `go.mod`, `cmd/chief/main.go`, and 26 files under `internal/`
- **Learnings for future iterations:**
  - `command find` bypasses the `fd` alias on this system
  - Bulk `sed` replacement is the right approach for mechanical module renames
  - All tests pass after the rename — no test fixtures or golden files reference the module path
---
