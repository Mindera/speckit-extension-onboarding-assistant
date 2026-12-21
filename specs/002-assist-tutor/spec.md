# Command Specification: speckit.assist.tutor

**Extension**: `speckit-extension-onboarding-assistant`
**Command ID**: `speckit.assist.tutor`
**Feature Branch**: `002-assist-tutor`
**Created**: 2026-06-25
**Status**: migrated
**Version Added**: 1.1.0

## Command Scenarios *(migrated — reverse-engineered from `commands/speckit.assist.tutor.md`)*

### Scenario 1 — Pre-task guidance: Developer planning their approach (Priority: P1)

A developer is about to implement a task and wants to know how to approach it correctly. The tutor identifies relevant specs, asks probing questions, points to applicable patterns, and does NOT provide a solution.

**Invocation**: `speckit.assist.tutor How should I implement the session timeout feature?`

**Detection signal**: Phrasing includes "how should I...", "what pattern...", "which approach...", "I'm about to..."

**Why this priority**: This is the primary onboarding use case — developers need guidance before they write code, not after.

**Acceptance Scenarios**:

1. **Given** relevant `tasks.md`, `spec.md`, and `plan.md` exist, **When** developer uses pre-task phrasing, **Then** command (a) acknowledges the task by citing its entry in `tasks.md`, (b) asks 1-3 probing questions, (c) points to applicable patterns from `constitution.md` and `plan.md`, (d) does NOT provide a solution or more than 5 lines of pseudocode
2. **Given** multiple tasks match the query, **When** developer asks, **Then** command asks a single clarifying question to identify the correct task before proceeding

---

### Scenario 2 — Approach feedback: Developer reviewing their implementation (Priority: P1)

A developer has implemented something and wants feedback on whether it aligns with project conventions.

**Invocation**: `speckit.assist.tutor I implemented the auth token refresh by storing it in localStorage — does this look right?`

**Detection signal**: Phrasing includes "I did...", "I implemented...", "does this look right...", "here's what I wrote..."

**Why this priority**: Catching convention violations early reduces review friction and prevents tech debt.

**Acceptance Scenarios**:

1. **Given** relevant `constitution.md` and `tasks.md` exist, **When** developer describes their implementation, **Then** command emits a **Feedback** block with exactly three sub-sections:
   - **Strengths**: what aligns with conventions and good practice (always present — if fully compliant, confirms compliance)
   - **Convention Gaps**: specific principles from `constitution.md`/`spec.md` that the approach violates, with section citations, without providing a fix
   - **Improvement Direction**: directional hints as questions or principles — NOT corrected code
2. **Given** developer asks for corrected code, **When** within Approach feedback mode, **Then** command declines, explains its guidance-only role, and redirects toward self-discovery

---

### Scenario 3 — Production triage: Urgent incident support (Priority: P2)

A developer is managing an active production incident and needs rapid structured diagnostic reasoning.

**Invocation**: `speckit.assist.tutor We have a production outage — the auth service is returning 500s`

**Detection signal**: Overall urgency framing; keywords: "production", "urgent", "outage", "incident", "hotfix", "critical bug" — intent takes precedence over keywords alone

**Acceptance Scenarios**:

1. **Given** relevant `plan.md` architectural context exists, **When** developer signals urgency, **Then** command (a) acknowledges urgency, (b) shifts to concise directive tone, (c) retrieves relevant architectural context from `plan.md`, (d) provides a structured diagnostic approach: what to check first, which decisions are most likely relevant, what failure modes to consider — not a fix
2. **Given** no relevant spec or plan exists for the affected area, **When** developer signals urgency, **Then** command acknowledges the knowledge gap explicitly and guides through general diagnostic reasoning aligned to constitution principles

---

### Scenario 4 — Session continuation: Follow-up within an active session (Priority: P2)

A developer is continuing a conversation that was established earlier in the same Claude Code session.

**Detection signal**: Developer is replying to a prior tutor question or providing follow-up context within the same session.

**Acceptance Scenarios**:

1. **Given** prior tutor context exists in the session (task identified, questions asked, feedback given), **When** developer provides follow-up input, **Then** command builds on prior guidance without re-asking already-answered questions and continues in the previously established mode unless the developer signals a topic shift

---

### Scenario 5 — Empty arguments: No input provided (Priority: P1)

**Acceptance Scenarios**:

1. **Given** developer invokes command with no arguments (`$ARGUMENTS` is empty), **When** command starts, **Then** command emits an onboarding prompt asking developer to describe: (1) which task they are working on, (2) their current approach or question, (3) the issue they need to reason through — and does NOT proceed further until developer responds

---

### Scenario 6 — Session completion detection (Priority: P3)

**Detection signals**: "done", "thanks", "I'll take it from here", "got it", or a clearly new unrelated topic.

**Acceptance Scenarios**:

1. **Given** completion signal detected, **When** command responds, **Then** it emits a **Session Summary** block containing: Agreed direction, Key conventions to remember, Open questions to resolve independently — then closes the session

---

### Edge Cases

- What happens when developer asks for code generation? → Command declines, explains guidance-only role, redirects toward self-discovery
- What happens when `specs/*/tasks.md` is absent? → Command warns but continues with constitution-only guidance *(soft prerequisite — see Gaps)*
- What happens when multiple tasks match? → Command asks a single clarifying question; does not assume the correct task
- What happens when `constitution.md` is the blank placeholder template? → Prerequisite 2 fails; command stops with a clear message

## Command Requirements *(migrated)*

### Functional Requirements

- **FR-001**: Command MUST handle empty `$ARGUMENTS` by emitting an onboarding prompt and waiting for developer response — not proceeding
- **FR-002**: Command MUST detect one of four interaction modes from `$ARGUMENTS`: Pre-task guidance, Approach feedback, Production triage, Session continuation
- **FR-003**: Command MUST be read-only — no file creation, modification, or deletion in the consuming project
- **FR-004**: Command MUST close every response with a `## Sources Referenced` block listing all consulted files
- **FR-005**: Command MUST emit a `## Session Summary` block when developer signals session completion
- **FR-006**: Command MUST decline code generation requests, explain its guidance-only role, and redirect toward self-discovery
- **FR-007**: Approach feedback responses MUST include three sub-sections: Strengths, Convention Gaps (with constitution citation), Improvement Direction
- **FR-008**: Pseudocode or illustrative snippets MUST NOT exceed 5 lines in any response; anything longer must be declined

### Command File Structure Requirements

- **CFR-001**: ✅ Command file follows canonical structure — `# Guide New Developers` heading added; all five sections present in correct order (Constitution Section V)

### Extension Manifest Requirements

- **EMR-001**: ✅ Command declared in `extension.yml` under `provides.commands` with matching name, file, description
- **EMR-002**: ✅ `CHANGELOG.md` includes v1.1.0 entry (2026-06-25)

## Success Criteria *(migrated)*

- **SC-001**: Command correctly classifies all four interaction modes from natural language phrasing alone
- **SC-002**: Approach feedback always includes all three sub-sections: Strengths, Convention Gaps (with citation), Improvement Direction
- **SC-003**: Production triage shifts to concise directive tone and never provides a fix
- **SC-004**: Session Summary emitted on all completion signal variants
- **SC-005**: No response contains more than 5 lines of pseudocode

## Assumptions

- Consuming project has Spec Kit >= 0.9.0 installed
- Consuming project's `.specify/memory/constitution.md` contains real project principles (not the blank template)
- Developer is working within an active Claude Code session (session continuation mode requires in-session memory)

## Identified Gaps

- ✅ **CFR-001 resolved**: `# Guide New Developers` H1 heading added to `commands/speckit.assist.tutor.md`.
- ⚠️ **Soft prerequisite conflict**: Prerequisite 3 says "warn if absent; do not abort" for `specs/*/tasks.md`. This partially conflicts with Constitution Section VI (Graceful Prerequisite Failure), which states commands MUST stop when a prerequisite is unmet. The tutor's degraded-but-functional fallback is intentional but undocumented as a justified exception in the constitution. Requires a constitution amendment or command update to resolve.
- ⚠️ **Session continuation scope**: This mode relies on in-session Claude Code memory. Behaviour when a developer invokes the tutor in a fresh session without prior context is undefined — command may silently treat the message as pre-task guidance or approach feedback mode instead.
