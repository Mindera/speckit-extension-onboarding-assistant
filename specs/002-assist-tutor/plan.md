# Implementation Plan: speckit.assist.tutor

**Branch**: `002-assist-tutor` | **Date**: 2026-06-25 | **Spec**: `specs/002-assist-tutor/spec.md`

**Status**: migrated — reverse-engineered from `commands/speckit.assist.tutor.md`

## Summary

`speckit.assist.tutor` is the second command added to the Onboarding Assistant extension (v1.1.0). It provides a guidance-only mentoring interface for developers working within a Spec Kit project. Unlike `speckit.assist.ask`, which answers direct questions, the tutor detects the developer's interaction mode (pre-task planning, approach feedback, production triage, or session continuation), loads relevant spec artifacts as context, and guides the developer through reasoning using questions and principles — never providing complete implementations. It enforces a hard pseudocode cap of 5 lines and emits a Session Summary on session completion.

## Technical Context

**Extension type**: Spec Kit Extension — Markdown-defined command interpreted by Claude Code
**Primary artefact**: `commands/speckit.assist.tutor.md` (104 lines)
**Integration**: Claude Code harness (`speckit_version >= 0.9.0`)
**Storage**: Read-only; reads from `specs/*/tasks.md`, `specs/*/spec.md`, `specs/*/plan.md`, `.specify/memory/constitution.md`
**Testing**: Manual verification — invoke in a consuming project across all four modes and verify response structure
**Target platform**: Any project with Claude Code + Spec Kit >= 0.9.0
**Performance goals**: Guidance quality and convention accuracy over response speed
**Constraints**: Read-only (Constitution Section VI); guidance-only — no complete implementations; pseudocode ≤5 lines; must cite all sources

## Constitution Check *(retroactive — as of 2026-06-26)*

- [x] Command file follows canonical structure: frontmatter → `# title` → `## User Input` → `## Prerequisites` → `## Outline` → `## Rules` (Section V) ✅ — `# Guide New Developers` added
- [x] Command declared in `extension.yml` under `provides.commands` with matching name, file, description (Section II) ✅
- [x] Command is strictly read-only — no writes to consuming project (Section VI) ✅
- [x] Every response path closes with `## Sources Referenced` (Outline Step 5) (Section VI) ✅
- [x] `CHANGELOG.md` entry written for v1.1.0 (Section IV) ✅
- [x] `extension.yml` version bumped to `1.1.0` (Section IV) ✅
- [ ] Prerequisite 3 behaviour consistent with Constitution Section VI Graceful Prerequisite Failure — ⚠️ **DIVERGES: soft-fail instead of stop**

## Project Structure

### Documentation (this feature)

```text
specs/002-assist-tutor/
├── spec.md              # Command scenarios, requirements, success criteria (migrated)
├── plan.md              # This file (migrated)
└── tasks.md             # Implementation tasks, all complete (migrated)
```

### Extension Artefacts

```text
commands/
└── speckit.assist.tutor.md   # Command definition — 104 lines
                               #   Prerequisites: 3 (specify/, constitution.md, tasks.md [soft])
                               #   Outline: 6 steps (empty args → mode detect → load KB → respond → cite → session end)
                               #   Interaction modes: 4 (pre-task, feedback, triage, continuation)
                               #   Rules: 7 (read-only, guidance-only, pseudocode ≤5, cite, gaps, decline code, no fabrication)

extension.yml                  # Updated at v1.1.0: second command entry added
CHANGELOG.md                   # v1.1.0 entry: 2026-06-25
```

## Complexity Tracking

> Constitution violations requiring justification

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| CFR-001: Missing `# title` heading | Inadvertent omission — no intent to diverge | N/A — fix required, not a justified exception |
| Prerequisite 3 soft-fail vs. Section VI stop | Tutor remains useful with constitution-only guidance even when `tasks.md` is absent; a hard stop would frustrate developers in projects that haven't fully migrated specs | Hard stop would make the command unusable in partially-migrated projects, reducing adoption of SDD workflow |
