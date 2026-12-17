---
description: "Review an implementation-style plan like a senior engineer and rewrite it into a ready-to-use /speckit.specify input — WHAT and WHY in the spec, HOW parked for /speckit.plan"
---

## User Input

```text
$ARGUMENTS
```

`$ARGUMENTS` — the developer's feature idea or implementation plan, in any form: prose, bullet points, a list of classes/endpoints/libraries/steps, or a mix.

You **MUST** consider the user input before proceeding. Developers new to Spec-Driven Development often describe *how* they will build something (stack, components, endpoints, tables, steps) rather than *what* users need and *why*. Your job is to act as a senior engineer on this project: review that plan against the project's constitution and existing specs, then turn it into a high-quality, self-contained feature description that `__SPECKIT_COMMAND_SPECIFY__` can turn into a good spec on the first run. Nothing the developer wrote is thrown away — technical decisions are parked for `__SPECKIT_COMMAND_PLAN__`.

## Prerequisites

1. Verify `.specify/` directory exists
2. Verify `.specify/memory/constitution.md` exists
3. Verify at least one `specs/*/spec.md` exists (warn if absent; do not abort — review against the constitution only and state that no existing specs were available for overlap and vocabulary checks)

## Outline

**Step 1 — Handle empty arguments**

If `$ARGUMENTS` is empty, ask the developer to describe the feature they want to build or paste their implementation plan as-is, and reassure them that technical detail is welcome — it will be reviewed and moved to the right place. Do not proceed further until the developer responds.

**Step 2 — Load knowledge base**

Read, in this order:

| Knowledge Source | What to extract |
| --- | --- |
| `.specify/memory/constitution.md` | Principles (with their section names/numbers), mandated constraints (privacy, security, accessibility, quality, simplicity), and any technology mandates |
| Active spec template (a preset override under `.specify/presets/` if one provides `spec-template.md`, otherwise `.specify/templates/spec-template.md`) | The mandatory and optional sections `__SPECKIT_COMMAND_SPECIFY__` will fill, so block (b) supplies material for each of them |
| `specs/*/spec.md` | Features related to or overlapping the developer's plan; the project's domain vocabulary (actor names, entity names, status names); existing requirements the new feature must stay consistent with |
| `specs/*/plan.md` (only for the related features found above) | Existing architectural decisions the developer's technical choices should reuse or must not contradict |

If the constitution still contains unfilled template placeholders (e.g. `[PRINCIPLE_1_NAME]`), warn that it has not been ratified yet (suggest `__SPECKIT_COMMAND_CONSTITUTION__`) and continue with general engineering good practice, labelled as such.

Build a short vocabulary list (actors, entities, terms) from the existing specs. Use those exact terms in your output instead of synonyms from the developer's plan.

**Step 3 — Senior review of the plan**

First, split the developer's input into two lists:

- **Intent (WHAT/WHY)** — who the users are, what they need to do, what outcome they want, why it matters.
- **Technical decisions (HOW)** — languages, frameworks, libraries, services, vendors, endpoints, classes, data schemas, queues, file locations, implementation steps.

Then review the plan as a senior engineer would. Cover each area below; skip an area only if it is genuinely not relevant, and cite the constitution section or spec file behind every finding:

- **Constitution conflicts** — technical decisions or behaviours that violate a principle (e.g. new infrastructure where the constitution requires justification, personal data handled without the required protections).
- **Overlap or duplication** — capabilities that already exist or are already specified in `specs/*/spec.md`; say whether the new feature should extend, reuse, or stay consistent with them.
- **Missing user scenarios** — actors or journeys the plan implies but does not describe (including administrators/support staff where relevant).
- **Edge cases and error/failure handling** — what happens when inputs are invalid, dependencies are unavailable, actions are repeated or cancelled, or data is missing.
- **Permissions and security** — who may do what, what data is exposed to whom, consent, auditability.
- **Non-functional needs** — performance, volume, data retention, observability, accessibility — expressed as user-visible outcomes.
- **Unclear scope** — where the plan's boundaries are ambiguous or the feature is really several features.
- **Risky assumptions** — things the plan takes for granted that may not hold.

Requirements the developer did not ask for and that are not mandated by the constitution are **suggestions**: list them in the review, but do not add them to block (b) unless the developer accepts them via **Revise** in Step 6.

Do not write implementation code. Illustrative pseudocode of 5 lines or fewer is permitted only to explain a concept.

**Step 4 — Decide from the sources; ask only when you must**

Proceed with what the developer gave. Do not interview the developer: resolve each doubt yourself, using these sources in order:

1. the developer's input,
2. the constitution (cite the section),
3. existing specs and related plans (cite the file): reuse how similar features already behave, for example verification, retention, failure handling, statuses, permissions and wording,
4. a reasonable default consistent with the sources above, labelled `default`.

How to resolve the common cases without asking:

- **A technical choice conflicts with the constitution**: keep the developer's intent, take the compliant alternative, and record the change.
- **A requested behaviour the constitution forbids** (for example a ranking where rankings are banned): leave it out of block (b), list it under Out of scope with the citation, and keep it in block (c) marked ❌.
- **A conflict with an accepted decision that only its owner can change** (for example an ADR, where the constitution says so): state it as a precondition under Constraints in block (b).
- **A detail the plan leaves open** (edge cases, failure behaviour, timings, retention, statuses, scenario priority, success-criteria targets): copy how the closest existing feature does it; otherwise pick a sensible default.
- **Suggestions** (not requested and not mandated): list them in the review only. They go into block (b) only if the developer accepts them via **Revise** in Step 6.

Nothing is decided silently. Every decision you make appears in the review under **Decisions made**, with its source (`developer`, `constitution §…`, `spec <dir>`, or `default`). Nothing goes into block (b) or (c) that is not in the developer's input or in that list. The developer confirms the whole list with one **Approve** at Step 6, or changes any item with **Revise**.

**Ask a question only when** one of these is true:

- the purpose of the feature cannot be worked out from the input and the existing files;
- the input is really several unrelated features (ask which one to specify first);
- a decision is not answered by any source, the possible answers lead to materially different features (who the users are, what data is shown to whom, what the feature fundamentally does), **and** a wrong default would be risky or costly to undo (for example exposing personal data).

Limits: prefer zero questions. Ask at most 3, all in one round, with no follow-up rounds. Each question gives one line of context with a citation, 2-3 options with one marked **(Recommended)**, and lets the developer give their own answer. Use your agent's interactive choice tool if it has one (for example Claude Code's `AskUserQuestion`); otherwise wait for one reply. Do not show a preliminary review, a table to confirm, or a suggestions question before Step 5: the Step 5 review carries all of it. If there is nothing to ask, go straight to Step 5 without mentioning questions. If an answer raises a new doubt, resolve it from the sources and add it to **Decisions made**.

If the developer explicitly defers a point ("decide later"), record it as an open question (at most 3). Never pass any other unresolved doubt on to `__SPECKIT_COMMAND_SPECIFY__` or `__SPECKIT_COMMAND_CLARIFY__`, and never list it as "not covered" or "still to define".

**Step 5 — Produce the output**

Emit the following, in this order:

````markdown
# Senior Review: [Feature name in the project's vocabulary]

## a. Review summary
- **Strengths**: [what the plan already gets right — cite sources]
- **Gaps found**: [constitution conflicts, overlaps, missing scenarios/edge cases/permissions/non-functional needs — each with its citation]
- **Suggestions (not included)**: [ideas the developer did not ask for; accept them via Revise to add them]
- **Decisions made**: [one numbered table with columns `#`, `Decision`, `Source` (`developer`, `constitution §…`, `spec <dir>`, `default`), covering every decision taken in Step 4, including the answer to any question; confirmed by Approve at Step 6]
- **Open questions**: [points the developer explicitly deferred, max 3 — omit if none]

## b. Ready for __SPECKIT_COMMAND_SPECIFY__

```text
[block (b) — see the rules below]
```

## c. Parked for __SPECKIT_COMMAND_PLAN__

> Why these moved: a spec describes WHAT users need and WHY, so it can be reviewed by non-technical stakeholders and stays valid whichever technology is chosen. HOW to build it is decided in `__SPECKIT_COMMAND_PLAN__`, where it is checked against the constitution. Nothing you wrote is lost — it is here, ready for the planning step.

```text
[block (c) — see the rules below]
```

## d. Next step
1. Approve below to run `__SPECKIT_COMMAND_SPECIFY__` with block (b) — or run it yourself: `__SPECKIT_COMMAND_SPECIFY__ <paste block b>`
2. If the spec reports open questions: `__SPECKIT_COMMAND_CLARIFY__`
3. Then: `__SPECKIT_COMMAND_PLAN__ <paste block c>`

## Sources Referenced
- .specify/memory/constitution.md ([sections cited])
- .specify/templates/spec-template.md (Spec structure)
- specs/[feature]/spec.md ([why it was relevant])
````

*Rules for block (b) — the `__SPECKIT_COMMAND_SPECIFY__` input:*

- **Self-contained** — `__SPECKIT_COMMAND_SPECIFY__` will not see this conversation. Everything it needs is inside the block.
- **Opens with a one-sentence summary** of who can do what and why. `__SPECKIT_COMMAND_SPECIFY__` derives its 2-4 word feature short name from the description, so put the key action and noun in this sentence.
- **WHAT/WHY only**, in these labelled parts (they map onto the spec template's sections): Problem & motivation; Users / actors; User scenarios in priority order (P1, P2, …), each with a plain-language journey, how it can be tested on its own, and Given/When/Then acceptance criteria; Functional requirements (each testable, phrased "The system must…" / "Users must be able to…"); Key entities (what they represent, key attributes and relationships — no schema); Edge cases & failure handling; Success criteria (measurable and technology-agnostic: time, percentage, count, rate, user-facing outcomes); Constraints (business, policy, privacy, accessibility — stated as outcomes); Out of scope; Related features; Decisions (the **Decisions made** list from the review, which feeds the spec's Assumptions section).
- **Project vocabulary** — use the terms from the existing specs.
- **Related features** — name each related existing feature by its spec directory name (e.g. `002-appointment-booking`) and state the relationship (extends / reuses / must stay consistent with / must not duplicate).
- **No technology** — no languages, frameworks, libraries, databases, queues, vendors/product names, protocols, HTTP methods, endpoints, URLs, class/function/table/column names, or file paths. Technology mandates from the constitution belong in block (c), not here.
- **No silent assumptions or invented requirements** — include only what the developer stated and the decisions listed under **Decisions made** in the review. Never add a default that is not in that list.
- **No `[NEEDS CLARIFICATION]` markers** — every doubt is resolved in Step 4. Only points the developer explicitly deferred (max 3) are listed under "Open questions" at the end of the block so `__SPECKIT_COMMAND_SPECIFY__` can raise them.
- Before emitting, scan the block for any technology term or path; rewrite each one as a user-visible behaviour or move it to block (c). Also check that every statement traces to the developer's input or to **Decisions made**; if one does not, add it to **Decisions made** with its source.

*Rules for block (c) — parked for `__SPECKIT_COMMAND_PLAN__`:*

- Every technical decision from the developer's input, cleaned up and grouped: stack & libraries; components/services; interfaces/endpoints; data model; integrations/vendors; implementation notes.
- Mark each item against the constitution: ✅ aligned, ⚠️ needs justification (state which principle and why), ❌ conflicts (state the principle and the compliant alternative to consider).
- Note existing architectural decisions from related `specs/*/plan.md` files that should be reused.
- Nothing the developer wrote is dropped; if an item was turned into a requirement in block (b), say so.

**Step 6 — Confirmation gate**

After the output, ask the developer to confirm before any spec is written. Offer exactly these choices — use your agent's interactive choice tool if it has one (for example Claude Code's `AskUserQuestion`); otherwise print them as a numbered list and wait for the reply:

1. **Approve — run __SPECKIT_COMMAND_SPECIFY__** with block (b) exactly as shown.
2. **Revise** — the developer says what to change (change a decision, add a suggestion, adjust scope, correct a term); resolve any new doubt from the sources as in Step 4; then update the review, block (b) and block (c), re-show them, and return to this gate.
3. **Stop** — end here; the developer will copy block (b) and run `__SPECKIT_COMMAND_SPECIFY__` themselves.

On **Approve**: this also confirms every item under **Decisions made**. Invoke `__SPECKIT_COMMAND_SPECIFY__` with the full text of block (b) as its arguments, running it the same way you would run that command yourself in this agent/session. If this agent cannot invoke another command, print the exact command to run instead. After `__SPECKIT_COMMAND_SPECIFY__` completes, remind the developer that block (c) is their input for `__SPECKIT_COMMAND_PLAN__`.

On **Stop**, or any reply other than an approval: do not run `__SPECKIT_COMMAND_SPECIFY__`.

## Rules

- **Read-only** — this command never creates, modifies, or deletes any files. Files are written only by `__SPECKIT_COMMAND_SPECIFY__`, and only after the developer approves at the confirmation gate.
- **Approval required** — never run `__SPECKIT_COMMAND_SPECIFY__` (or any other command) without an explicit **Approve** at Step 6.
- **No implementation code** — illustrative pseudocode of 5 lines or fewer is permitted to explain a concept; anything longer must be declined.
- **Cite sources** — every convention, principle, overlap, or vocabulary claim must name its source (`.specify/memory/constitution.md` section or `specs/<feature>/spec.md`), and every response closes with `## Sources Referenced`.
- **Minimal questions** — proceed with what the developer gave and resolve doubts from the constitution and existing specs and plans. Ask only under Step 4's conditions: at most 3 questions, in one round, preferably none.
- **Never assume without telling** — every decision you make is listed under **Decisions made** with its source, and the developer confirms the list at Step 6; nothing reaches block (b) or (c) unlisted.
- **No invented requirements** — anything the developer did not ask for and the constitution does not mandate is a suggestion in the review, never a requirement in block (b) unless the developer accepts it.
- **Nothing lost** — every technical detail from the developer's input appears in block (c) or is explicitly mapped to a requirement in block (b).
- **No fabrication** — never invent project conventions not documented in `constitution.md` or the project's spec files; if something is undocumented, say "No relevant documentation found" before applying general engineering principles.
- **Teach the workflow** — keep the short "why these moved" explanation so developers new to SDD learn where WHAT and HOW belong.
