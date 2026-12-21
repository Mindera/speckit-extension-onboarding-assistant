# Implementation Plan: speckit.assist.ask

**Branch**: `main` *(migrated — originally developed on main)* | **Date**: 2026-06-11 | **Spec**: `specs/001-assist-ask/spec.md`

**Status**: migrated — reverse-engineered from `commands/speckit.assist.ask.md`

## Summary

`speckit.assist.ask` is the first command added to the Onboarding Assistant extension (v1.0.0). It provides a read-only query interface that allows developers to ask natural language questions about a consuming project's features, architecture, and implementation rationale. The command classifies query intent (How / Why / Where), retrieves relevant spec artifacts from `specs/*/`, optionally cross-references source code, synthesises an answer, and closes every response with a `## Sources Referenced` section. It was the foundational command establishing the extension's core read-only, spec-first, cite-all-sources principles.

## Technical Context

**Extension type**: Spec Kit Extension — Markdown-defined command interpreted by Claude Code
**Primary artefact**: `commands/speckit.assist.ask.md` (71 lines)
**Integration**: Claude Code harness (`speckit_version >= 0.9.0`)
**Storage**: Read-only; reads from `specs/*/spec.md`, `specs/*/plan.md`, `specs/*/tasks.md`, `.specify/memory/constitution.md`
**Testing**: Manual verification — invoke in a consuming project with populated `specs/` and verify response shape
**Target platform**: Any project with Claude Code + Spec Kit >= 0.9.0
**Performance goals**: Response accuracy and spec-fidelity over latency
**Constraints**: Read-only (Constitution Section VI); must cite all sources; spec-first before code inference

## Constitution Check *(retroactive — as of 2026-06-26)*

- [x] Command file follows canonical structure: frontmatter → `# title` → `## User Input` → `## Prerequisites` → `## Outline` → `## Rules` (Section V) ✅
- [x] Command declared in `extension.yml` under `provides.commands` with matching name, file, description (Section II) ✅
- [x] Command is strictly read-only — no writes to consuming project (Section VI) ✅
- [x] Response format includes `## Sources Referenced` in output format (Outline Step 5) (Section VI) ✅
- [x] `CHANGELOG.md` entry written for v1.0.0 (Section IV) ✅
- [x] `extension.yml` version set to `1.0.0` (Section IV) ✅

## Project Structure

### Documentation (this feature)

```text
specs/001-assist-ask/
├── spec.md              # Command scenarios, requirements, success criteria (migrated)
├── plan.md              # This file (migrated)
└── tasks.md             # Implementation tasks, all complete (migrated)
```

### Extension Artefacts

```text
commands/
└── speckit.assist.ask.md    # Command definition — 71 lines
                              #   Prerequisites: 3 (specify/, constitution.md, specs/)
                              #   Outline: 5 steps (classify → retrieve → cross-ref → synthesise → format)
                              #   Rules: 5 (read-only, spec-first, cite, acknowledge gaps, feature origins)

extension.yml                 # First command entry added at v1.0.0
CHANGELOG.md                  # v1.0.0 entry: 2026-06-11
```

## Complexity Tracking

No constitution violations. No complexity justification required.
