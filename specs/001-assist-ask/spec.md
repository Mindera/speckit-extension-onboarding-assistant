# Command Specification: speckit.assist.ask

**Extension**: `speckit-extension-onboarding-assistant`
**Command ID**: `speckit.assist.ask`
**Feature Branch**: `main` *(migrated — originally developed on `main`)*
**Created**: 2026-06-11
**Status**: migrated
**Version Added**: 1.0.0

## Command Scenarios *(migrated — reverse-engineered from `commands/speckit.assist.ask.md`)*

### Scenario 1 — How-query: Understanding feature implementation (Priority: P1)

A developer new to the project wants to understand how a specific feature works. They invoke the command with a natural language question that begins with or implies "How".

**Invocation**: `speckit.assist.ask How does the payment retry mechanism work?`

**Why this priority**: This is the primary use case — developers need to understand feature behaviour before they can extend or debug it.

**Acceptance Scenarios**:

1. **Given** `specs/` contains a relevant feature with `spec.md` and `plan.md`, **When** developer asks "How does X work?", **Then** command reads `spec.md` (requirements) and `plan.md` (implementation approach), synthesizes an answer, and closes with `## Sources Referenced` citing the exact files consulted
2. **Given** `specs/` is absent or empty, **When** developer invokes command, **Then** prerequisite check fails immediately with a clear, actionable message and command stops

---

### Scenario 2 — Why-query: Understanding architectural decisions (Priority: P1)

A developer wants to understand the rationale behind a technical or architectural decision.

**Invocation**: `speckit.assist.ask Why do we use Redis for the auth system?`

**Why this priority**: Understanding "why" prevents developers from undoing deliberate decisions. This is the core onboarding value.

**Acceptance Scenarios**:

1. **Given** `.specify/memory/constitution.md` and relevant `plan.md` exist, **When** developer asks "Why did we choose X?", **Then** command reads `constitution.md` (project-wide principles) and relevant `plan.md` (technical context), explains the rationale, and cites both sources
2. **Given** no documentation covers the "why", **When** developer asks, **Then** command explicitly states "the rationale is undocumented" before attempting to infer from code

---

### Scenario 3 — Where-query: Locating implementation details (Priority: P2)

A developer needs to find where specific logic, validation rules, or components live in the source code.

**Invocation**: `speckit.assist.ask Where are the validation rules for user registration?`

**Why this priority**: Useful for navigation but secondary to understanding behaviour and rationale.

**Acceptance Scenarios**:

1. **Given** relevant `tasks.md` exists with component-to-file mappings, **When** developer asks "Where is X?", **Then** command maps the concept to source locations using `tasks.md` and provides specific file or module references

---

### Scenario 4 — Migrated feature awareness (Priority: P2)

A developer asks about a feature whose spec was reverse-engineered rather than originally SDD-specified.

**Acceptance Scenarios**:

1. **Given** a consulted spec has `status: migrated`, **When** developer asks about it, **Then** response notes that the spec was reverse-engineered and may contain identified gaps — developer should not treat it as authoritative without verification

---

### Edge Cases

- What happens when `$ARGUMENTS` is empty? → **Gap: not specified** — command behaviour is undefined; considered a known gap
- What happens when `specs/` is absent? → Prerequisite check fails; command emits clear message and stops
- What happens when no specs match the query? → Command acknowledges missing context explicitly before attempting code inference
- What happens when multiple specs are equally relevant? → Command synthesizes from all matches and cites each

## Command Requirements *(migrated)*

### Functional Requirements

- **FR-001**: Command MUST classify query intent as "How", "Why", or "Where" before retrieving context
- **FR-002**: Command MUST be read-only — no file modification or artifact generation in the consuming project
- **FR-003**: Command MUST cite every source consulted in a `## Sources Referenced` section closing every response
- **FR-004**: Command MUST state "the rationale is undocumented" explicitly when documentation is absent — not fabricate an answer
- **FR-005**: Command MUST note when a consulted spec carries `status: migrated`

### Command File Structure Requirements

- **CFR-001**: ✅ Command file follows canonical structure — frontmatter → `# title` → `## User Input` → `## Prerequisites` → `## Outline` → `## Rules` (Constitution Section V)

### Extension Manifest Requirements

- **EMR-001**: ✅ Command declared in `extension.yml` under `provides.commands`
- **EMR-002**: ✅ `CHANGELOG.md` includes v1.0.0 entry (2026-06-11)

## Success Criteria *(migrated)*

- **SC-001**: Command correctly routes How/Why/Where queries to the appropriate knowledge sources (spec.md + plan.md / constitution.md + plan.md / tasks.md)
- **SC-002**: Every response includes a `## Sources Referenced` section with actual file paths from the consuming project
- **SC-003**: Command stops with an actionable message when any hard prerequisite is unmet — never proceeds silently
- **SC-004**: Command never modifies, creates, or deletes any file in the consuming project

## Assumptions

- Consuming project has Spec Kit >= 0.9.0 installed
- Consuming project's `specs/` directory follows the standard Spec Kit layout (`spec.md`, `plan.md`, `tasks.md` per feature)
- Developer provides a meaningful natural language question as `$ARGUMENTS`
- Claude Code harness is available in the consuming project's development environment

## Identified Gaps

- ⚠️ **Empty arguments**: Empty `$ARGUMENTS` handling is not specified in the Outline — command behaviour when invoked with no input is undefined. Recommend addressing in a follow-up patch.
- ⚠️ **Optional step enforcement**: Outline Step 3 (cross-reference code) is marked "Optional but recommended" — there is no enforcement; citation completeness depends on Claude's judgment at runtime.
