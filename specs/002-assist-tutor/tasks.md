---
description: "Task list for speckit.assist.tutor — migrated, all implementation tasks complete except known defect"
---

# Tasks: speckit.assist.tutor

**Status**: migrated — all tasks represent work completed as of v1.1.0 (2026-06-25), except T002 which identifies a known constitution violation

**Input**: Reverse-engineered from `commands/speckit.assist.tutor.md`

---

## Phase 1: Command Authoring

**Purpose**: Write the command Markdown file.

- [x] T001 Draft `commands/speckit.assist.tutor.md` with frontmatter, `## User Input`, `## Prerequisites`, `## Outline`, `## Rules`
- [x] T002 Add `# [Human-readable title]` H1 heading after frontmatter — added `# Guide New Developers`
- [x] T003 Define empty-arguments handling in Outline Step 1: emit onboarding prompt; do not proceed
- [x] T004 [P] Define 4-mode classification table in Outline Step 2: Pre-task guidance, Approach feedback, Production triage, Session continuation — with detection signals for each
- [x] T005 [P] Define knowledge base load order in Outline Step 3: tasks.md → spec.md → plan.md → constitution.md
- [x] T006 [P] Define 4 mode-appropriate response patterns in Outline Step 4:
  - Pre-task: acknowledge task + probing questions + patterns (no solution)
  - Approach feedback: Strengths + Convention Gaps + Improvement Direction
  - Production triage: concise diagnostic approach (no fix)
  - Session continuation: build on prior context
- [x] T007 [P] Define session-completion detection in Outline Step 6: emit Session Summary block
- [x] T008 [P] Write 7 Rules: read-only, guidance-only, pseudocode ≤5 lines, cite sources, acknowledge gaps, decline code, no fabrication

---

## Phase 2: Extension Manifest Update

- [x] T009 Declare `speckit.assist.tutor` in `extension.yml` under `provides.commands`
- [x] T010 Bump `extension.yml` version to `1.1.0` (MINOR — new command added)

---

## Phase 3: Changelog Update

- [x] T011 Add v1.1.0 entry to `CHANGELOG.md` (2026-06-25): "Add `/speckit.assist.tutor` command..."

---

## Phase 4: Manual Verification

- [ ] T012 Verify Pre-task guidance mode in a consuming project: response includes task citation, probing questions, pattern references — no solution provided *(not documented as formally completed)*
- [ ] T013 Verify Approach feedback mode: response includes all three sub-sections (Strengths, Convention Gaps with citation, Improvement Direction) *(not documented as formally completed)*
- [ ] T014 Verify Production triage mode: response shifts to concise directive tone; no fix provided *(not documented as formally completed)*
- [ ] T015 Verify empty arguments: command emits onboarding prompt and stops *(not documented as formally completed)*
- [ ] T016 Verify Session Summary emitted correctly on completion signal *(not documented as formally completed)*

---

## Dependencies & Execution Order

- Phase 1 → Phase 2 → Phase 3 → Phase 4 (sequential)
- T004–T008 within Phase 1 can run in parallel (independent sections of the command file)

---

## Identified Gaps

- ❌ **T002 (open)**: `# [title]` H1 heading absent from `commands/speckit.assist.tutor.md` — Constitution Section V violation. This is the only remaining implementation task not yet complete. Fix in the next PATCH release.
- ⚠️ **T012–T016 (open)**: No documented evidence of formal multi-mode verification before release. Recommend completing these before next release.
- ⚠️ **Prerequisite 3 design**: Soft-fail behaviour for missing `tasks.md` (warn; continue) is intentional but conflicts with Constitution Section VI. Documented in `plan.md` Complexity Tracking as a justified exception. Constitution amendment recommended to formalise this pattern for "soft" prerequisites.
- ⚠️ **Session continuation scope**: In-session memory dependency means behaviour in a fresh session is undefined. No mitigation implemented.
