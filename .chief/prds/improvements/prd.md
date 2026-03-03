# PRD: Smarter Agent Workflow & TUI Improvements

## Introduction

Chief currently runs Claude in a simple loop: pick the next story by priority, implement it, commit, repeat. Each iteration is stateless — Claude gets a story and a free-text progress file, with no structured planning, no acceptance criteria verification protocol, no dependency awareness, and no intelligent failure recovery.

This PRD upgrades Chief's agent workflow from a "blind executor" to a "thinking engineer" — an agent that plans before coding, verifies each acceptance criterion individually, learns structured lessons across iterations, respects story dependencies, and recovers intelligently from failures. It also fixes the TUI details panel overflow issue where long content pushes the view out of bounds.

## Goals

- Add a pre-implementation analysis phase where Claude reads the codebase and plans before writing code
- Enforce individual acceptance criteria verification (not just "run tests")
- Replace free-text progress with structured knowledge transfer between iterations
- Support story dependency declarations so stories execute in correct order
- Implement smart retry with failure analysis and strategy adjustment on errors
- Fix the details panel content overflow in the TUI so long content is scrollable
- Update documentation to reflect all new features and maintain accuracy
- Update CHANGELOG.md following the project's release conventions

## User Stories

### US-001: Story dependency declaration and resolution
**Priority:** 1
**Description:** As a PRD author, I want to declare dependencies between stories (e.g., US-003 depends on US-001) so that stories execute in the correct order regardless of priority numbers.

**Acceptance Criteria:**
- [ ] `UserStory` struct in `internal/prd/types.go` has a new `DependsOn []string` field (JSON: `"dependsOn"`)
- [ ] `NextStory()` in `internal/prd/types.go` skips stories whose dependencies haven't all passed yet
- [ ] If a story has `dependsOn: ["US-001", "US-002"]`, it is only picked when both US-001 and US-002 have `passes: true`
- [ ] Priority is still used as tiebreaker among eligible (unblocked) stories
- [ ] `convert_prompt.txt` is updated so the prd.md → prd.json conversion understands the `dependsOn` field
- [ ] Circular dependency detection: if no eligible story can be found but incomplete stories remain, emit an error event instead of looping forever
- [ ] Unit tests cover: basic dependency ordering, multi-dependency, circular detection, empty dependsOn treated as no dependencies
- [ ] Typecheck passes

### US-002: Structured knowledge base replacing free-text progress
**Priority:** 2
**Description:** As the agent loop, I want a structured knowledge base (JSON) instead of free-text progress.md so that cross-iteration learning is reliable and parseable rather than dependent on Claude correctly reading markdown.

**Acceptance Criteria:**
- [ ] New file `knowledge.json` is created alongside `prd.json` in the PRD directory with schema: `{ "patterns": [...], "completedStories": { "US-001": { "filesChanged": [...], "approach": "...", "learnings": [...] } } }`
- [ ] New `internal/prd/knowledge.go` file with types: `Knowledge`, `CompletedStoryRecord`, and functions: `LoadKnowledge()`, `SaveKnowledge()`, `KnowledgePath()`
- [ ] The agent prompt (`embed/prompt.txt`) instructs Claude to read `knowledge.json` at the start and update it after completing a story (instead of appending to progress.md)
- [ ] `progress.md` is still appended to as a human-readable log, but `knowledge.json` is the primary machine-readable knowledge store
- [ ] The TUI progress display (`renderDetailsPanel` in `dashboard.go`) reads from `knowledge.json` for completed story records and falls back to `progress.md` entries if no knowledge.json record exists
- [ ] A `prd.KnowledgeWatcher` watches `knowledge.json` for changes (similar to `ProgressWatcher`)
- [ ] Unit tests cover: load/save round-trip, missing file returns empty knowledge, knowledge path derivation
- [ ] Typecheck passes

### US-003: Pre-implementation analysis phase in agent prompt
**Priority:** 3
**Description:** As an autonomous agent, I want to analyze the codebase and plan my approach before writing code so that I make fewer mistakes and produce more coherent implementations.

**Acceptance Criteria:**
- [ ] The agent prompt (`embed/prompt.txt`) adds a mandatory "Analysis Phase" before implementation with these steps: (1) Read relevant source files, (2) Identify existing patterns and conventions, (3) List files that will need changes, (4) Outline the implementation approach in 3-5 bullet points
- [ ] The analysis output is written to the `approach` field in `knowledge.json` for the current story before implementation begins
- [ ] The prompt instructs Claude to read the `completedStories` section of `knowledge.json` to understand what previous iterations changed and how (architectural context)
- [ ] The prompt includes a "Think step by step" instruction that requires Claude to reason about edge cases before coding
- [ ] Typecheck passes

### US-004: Individual acceptance criteria verification protocol
**Priority:** 4
**Description:** As an autonomous agent, I want to verify each acceptance criterion individually and report pass/fail per criterion so that partial failures are visible and the next retry knows exactly what still needs work.

**Acceptance Criteria:**
- [ ] The agent prompt (`embed/prompt.txt`) adds a "Verification Phase" after implementation where Claude must check each acceptance criterion one by one
- [ ] The prompt instructs Claude to write verification results to `knowledge.json` under the story record: `"criteriaResults": [{ "criterion": "...", "passed": true/false, "evidence": "..." }]`
- [ ] Only when ALL criteria pass does Claude mark the story as `passes: true` in `prd.json`
- [ ] If any criterion fails, Claude must NOT commit and must NOT mark the story as passed — instead it should document what failed and why in knowledge.json and end the iteration (allowing smart retry on next iteration)
- [ ] The TUI details panel shows per-criterion pass/fail status when viewing a completed or in-progress story (green checkmark or red X next to each criterion), reading from knowledge.json
- [ ] Typecheck passes

### US-005: Smart retry with failure analysis
**Priority:** 5
**Description:** As an autonomous agent, when a story implementation fails (tests fail, criteria not met), I want to analyze WHY it failed and adjust my approach before retrying so that I don't repeat the same mistake.

**Acceptance Criteria:**
- [ ] The agent prompt (`embed/prompt.txt`) adds a "Failure Recovery" section: when reading `knowledge.json` and finding a story with `criteriaResults` containing failures, Claude must first analyze the failure, then plan a different approach before re-implementing
- [ ] Failed attempt records are preserved in `knowledge.json` under `"attempts": [{ "approach": "...", "criteriaResults": [...], "failureAnalysis": "..." }]` so the next iteration can see what was tried and why it failed
- [ ] The prompt explicitly instructs: "Do NOT retry the same approach. Read the previous failure analysis and choose a different strategy."
- [ ] If a story fails 3 times (3 attempt records in knowledge.json), Claude should skip it and move to the next eligible story, emitting a warning
- [ ] The TUI shows attempt count for failed stories (e.g., "Attempt 2/3" next to status)
- [ ] Typecheck passes

### US-006: Fix details panel content overflow
**Priority:** 6
**Description:** As a TUI user, I want the right-side details panel to handle long content properly so that text doesn't push the view out of bounds and become invisible.

**Acceptance Criteria:**
- [ ] The details panel (`renderDetailsPanel` in `dashboard.go`) clips content to the panel height instead of letting it overflow
- [ ] When content exceeds the panel height, a scroll position indicator is shown (e.g., percentage or "▼ more below")
- [ ] The `j`/`k` keys scroll the details panel content when the details panel has overflowing content (in addition to scrolling the stories list — the panel that scrolls depends on which has focus or a simple rule like: stories list scrolls to change selection, a separate key pair like `J`/`K` or `ctrl+j`/`ctrl+k` scrolls the details panel)
- [ ] `Home`/`End` keys jump to top/bottom of details panel content
- [ ] The panel remembers scroll position per story (switching between stories resets to top)
- [ ] Typecheck passes

### US-007: Display story dependencies in TUI
**Priority:** 7
**Description:** As a TUI user, I want to see story dependencies in the details panel so I understand why a story is blocked or what order things will execute in.

**Acceptance Criteria:**
- [ ] The details panel shows a "Dependencies" section listing dependency story IDs with their status (passed/pending/in-progress)
- [ ] Blocked stories show a "Blocked by: US-001, US-002" indicator in the stories list (left panel) using a distinct icon or color
- [ ] The stories list icon for blocked stories is visually distinct from pending stories (e.g., `⊘` for blocked vs `○` for pending)
- [ ] Typecheck passes

### US-008: Display per-criterion verification results in TUI
**Priority:** 8
**Description:** As a TUI user, I want to see which acceptance criteria passed or failed for each story so I can understand implementation progress at a granular level.

**Acceptance Criteria:**
- [ ] The details panel "Acceptance Criteria" section reads from `knowledge.json` criteriaResults when available
- [ ] Each criterion shows a status icon: `✓` green for passed, `✗` red for failed, `•` gray for not yet verified
- [ ] Failed criteria show the evidence/reason text below the criterion
- [ ] Attempt count is shown if the story has multiple attempts (e.g., "Attempt 2/3")
- [ ] Typecheck passes

### US-009: Update documentation for new features
**Priority:** 9
**Depends On:** US-001, US-002, US-003, US-004, US-005, US-006
**Description:** As a Chief user reading the docs, I want the documentation to accurately describe the new features (story dependencies, knowledge base, 3-phase workflow, smart retry, details panel scrolling) so I can understand and use them effectively.

**Acceptance Criteria:**
- [ ] `docs/concepts/prd-format.md` updated: document the `dependsOn` field in the prd.md and prd.json sections, add example showing story dependencies, update the "Story Selection Logic" section to include dependency resolution, add `knowledge.json` to the file structure listing
- [ ] `docs/reference/prd-schema.md` updated: add `dependsOn` field to the `UserStory` TypeScript interface, add field details section for `dependsOn`, update the full example to include a story with dependencies
- [ ] `docs/concepts/ralph-loop.md` updated: update the loop flowchart to show the 3-phase workflow (Analyze → Implement → Verify), add a section explaining knowledge.json and how cross-iteration learning works, document smart retry behavior (failure analysis, max 3 attempts, skip-and-continue), update the "Read State" table to include `knowledge.json`
- [ ] `docs/concepts/chief-directory.md` updated (if it exists): add `knowledge.json` to the directory structure listing with description
- [ ] New doc page or section documenting the knowledge base: explain `knowledge.json` schema, how patterns are accumulated, how failure records are preserved, and how the agent uses this for smarter decisions
- [ ] All doc code examples use valid syntax and match the actual implementation
- [ ] Typecheck passes (for any config.ts changes if sidebar entries are added)

### US-010: Update CHANGELOG.md for release
**Priority:** 10
**Depends On:** US-001, US-002, US-003, US-004, US-005, US-006, US-007, US-008, US-009
**Description:** As a project maintainer, I want the CHANGELOG.md updated with a new version entry documenting all changes in this release so that users can see what's new and the release follows the existing changelog conventions.

**Acceptance Criteria:**
- [ ] New version entry added at the top of `CHANGELOG.md` following the existing format (## [version] - date, with ### Features, ### Bug Fixes subsections)
- [ ] Version number follows semver: this is a minor release (new features, no breaking changes) — use the next minor version after 0.6.1 (i.e., 0.7.0)
- [ ] Features section lists: story dependencies (`dependsOn` field), structured knowledge base (`knowledge.json`), pre-implementation analysis phase, individual acceptance criteria verification, smart retry with failure analysis, details panel scrolling fix, dependency and verification display in TUI
- [ ] Bug Fixes section lists: details panel content overflow fix
- [ ] Comparison link added at the bottom of the file following existing convention (`[0.7.0]: https://github.com/ArtMin96/chief/compare/v0.6.1...v0.7.0`)
- [ ] The date field uses the actual current date at time of implementation
- [ ] Typecheck passes

## Functional Requirements

- FR-1: The `UserStory` struct must support an optional `dependsOn` field containing an array of story IDs
- FR-2: `NextStory()` must only return stories whose dependencies are all satisfied (all `dependsOn` IDs have `passes: true`)
- FR-3: Priority is used as a tiebreaker when multiple stories are eligible
- FR-4: Circular or unresolvable dependencies must be detected and reported as errors, not infinite loops
- FR-5: A `knowledge.json` file must be maintained alongside `prd.json` with structured records per story
- FR-6: The agent prompt must enforce a 3-phase workflow: Analyze → Implement → Verify
- FR-7: Each acceptance criterion must be individually verified with pass/fail and evidence recorded
- FR-8: Stories must only be marked `passes: true` when ALL criteria pass
- FR-9: Failed stories must record their failure analysis and previous approaches in knowledge.json
- FR-10: After 3 failed attempts on the same story, the agent must skip it and move to the next eligible story
- FR-11: The TUI details panel must clip content to panel height and support scrolling for overflow
- FR-12: The TUI must display dependency information, blocked status, and per-criterion verification results
- FR-13: Documentation pages (`docs/concepts/prd-format.md`, `docs/reference/prd-schema.md`, `docs/concepts/ralph-loop.md`) must be updated to reflect all new features
- FR-14: `CHANGELOG.md` must have a new version entry (0.7.0) following the existing format and listing all changes

## Non-Goals

- No changes to the `chief new` or `chief edit` interactive flows (those are separate PRD creation workflows)
- No changes to git commit strategy (still one commit per story)
- No automatic PRD generation from code analysis
- No multi-agent parallel execution within a single story (one Claude instance per story)
- No AI-powered story splitting (if a story is too large, that's a PRD authoring concern)
- No changes to the worktree or branch management system
- No changes to the completion screen, confetti, or post-completion actions (push/PR)
- No new documentation pages beyond updating existing ones (unless the knowledge base concept warrants its own page)
- No changes to the GoReleaser config or Homebrew formula (those are build-time concerns, not feature changes)

## Technical Considerations

- `knowledge.json` must be added to `.chief/` gitignore handling (same as other `.chief/` files — never committed)
- The `convert_prompt.txt` must be updated to understand the `dependsOn` field when converting prd.md to prd.json
- The `init_prompt.txt` should mention that stories can declare dependencies with `**Depends On:** US-001, US-002`
- The `embed.GetPrompt()` function needs to pass knowledge.json path as a new template variable
- The TUI details panel scrolling should use the same pattern as the existing `storiesScrollOffset` — a simple integer offset, not a full viewport/scrollbar component
- For the details panel, content should be pre-rendered to a string, split by lines, and then a visible window sliced based on offset — same approach used by `LogViewer` and `DiffViewer`
- The `prd.KnowledgeWatcher` should use the same `fsnotify` pattern as the existing `prd.Watcher` and `prd.ProgressWatcher`
- Documentation is VitePress-based in `docs/` — all doc files are markdown with YAML frontmatter
- The VitePress sidebar config in `docs/.vitepress/config.ts` may need a new entry if a knowledge base concept page is added
- CHANGELOG.md follows [Keep a Changelog](https://keepachangelog.com/) conventions with comparison links at the bottom
- The `.goreleaser.yaml` auto-generates release notes but excludes docs/test/chore commits — the manual CHANGELOG.md is the authoritative record

## Success Metrics

- Agent produces working implementations with fewer iterations per story (measured by average iterations-to-completion in progress logs)
- Zero instances of the details panel content being invisible due to overflow
- Stories with dependencies execute in correct order 100% of the time
- Failed stories show clear failure analysis and don't repeat the same broken approach
- Per-criterion verification results are visible in the TUI for all completed stories

## Open Questions

- Should the knowledge.json schema version be tracked for future migrations?
- Should there be a TUI indicator showing which phase the agent is in (Analyzing / Implementing / Verifying)?
- Should the 3-attempt failure limit be configurable in `.chief/config.yaml`?
- Should blocked stories be visually grouped separately in the stories list, or stay in priority order with just a different icon?
