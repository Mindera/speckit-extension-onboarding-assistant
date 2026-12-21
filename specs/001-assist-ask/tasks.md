---
description: "Task list for speckit.assist.ask — migrated, all implementation tasks complete"
---

# Tasks: speckit.assist.ask

**Status**: migrated — all tasks represent work already completed as of v1.0.0 (2026-06-11)

**Input**: Reverse-engineered from `commands/speckit.assist.ask.md`

---

## Phase 1: Command Authoring

**Purpose**: Write the command Markdown file.

- [x] T001 Draft `commands/speckit.assist.ask.md` with all five sections: frontmatter, `# title`, `## User Input`, `## Prerequisites`, `## Outline`, `## Rules`
- [x] T002 Define 3-intent query classification in Outline Step 1: How → spec.md + plan.md; Why → constitution.md + plan.md; Where → tasks.md + module maps
- [x] T003 Define 4-source knowledge lookup table in Outline Step 2: `specs/*/spec.md`, `specs/*/plan.md`, `specs/*/tasks.md`, `.specify/memory/constitution.md`
- [x] T004 [P] Include optional code cross-reference step (Outline Step 3) for mapping specs to current implementation
- [x] T005 [P] Define output format in Outline Step 5: `# Answer`, `## Rationale & Architecture`, `## Feature Details`, `## Sources Referenced`
- [x] T006 [P] Write 5 Rules: read-only, spec-first, cite sources, acknowledge missing context, respect feature origins

---

## Phase 2: Extension Manifest Update

- [x] T007 Declare `speckit.assist.ask` in `extension.yml` under `provides.commands` with `name`, `file`, `description`
- [x] T008 Set `extension.yml` version to `1.0.0`

---

## Phase 3: Changelog Update

- [x] T009 Add v1.0.0 entry to `CHANGELOG.md` (2026-06-11): "Add `/speckit.assist.ask` command..."

---

## Phase 4: Manual Verification

- [ ] T010 Verify in a consuming project with populated `specs/` — response includes correct sections and `## Sources Referenced` *(not documented as formally completed)*
- [ ] T011 Verify empty `$ARGUMENTS` handling — **gap: not specified in command; undefined behaviour**

---

## Dependencies & Execution Order

- Phase 1 → Phase 2 → Phase 3 → Phase 4 (sequential)
- T004, T005, T006 within Phase 1 can run in parallel

---

## Identified Gaps

- ⚠️ **T010**: No documented evidence of formal verification against a real consuming project before release
- ⚠️ **T011**: Empty `$ARGUMENTS` scenario not handled in the command's Outline — behaviour undefined; recommend a follow-up PATCH addressing this
- ⚠️ **T004**: Optional code cross-reference step has no enforcement mechanism — consistency depends on Claude's judgment
