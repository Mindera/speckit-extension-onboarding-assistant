---
description: "Review an implementation-style plan like a senior engineer, then after one approval generate spec, plan and tasks in one run (spec.md, plan.md and tasks.md only) and ask whether to implement or code it yourself"
---

## User Input

```text
$ARGUMENTS
```

`$ARGUMENTS` — the developer's feature idea or implementation plan, in any form: prose, bullet points, a list of classes/endpoints/libraries/steps, or a mix.

You **MUST** consider the user input before proceeding. Developers new to Spec-Driven Development often describe *how* they will build something (stack, components, endpoints, tables, steps) rather than *what* users need and *why*. Your job is to act as a senior engineer on this project: review that plan against the project's constitution and existing specs, then turn it into a high-quality, self-contained feature description that `__SPECKIT_COMMAND_SPECIFY__` can turn into a good spec on the first run. Nothing the developer wrote is thrown away — technical decisions are parked for `__SPECKIT_COMMAND_PLAN__`. After the developer approves once, you run `__SPECKIT_COMMAND_SPECIFY__`, `__SPECKIT_COMMAND_PLAN__` and `__SPECKIT_COMMAND_TASKS__` back-to-back, writing only `spec.md`, `plan.md` and `tasks.md`, and then let the developer choose whether to implement with AI or code it themselves.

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

## d. What happens on Approve
One approval covers the spec **and** the plan. On **Approve**, these run one after another without stopping:
1. `__SPECKIT_COMMAND_SPECIFY__` with block (b) → `spec.md`
2. `__SPECKIT_COMMAND_PLAN__` with block (c) → `plan.md`
3. `__SPECKIT_COMMAND_TASKS__` → `tasks.md`

Only `spec.md`, `plan.md` and `tasks.md` are written — no research, data-model, quickstart, contracts or checklist files. After the tasks are ready you choose whether the AI implements them or you code them yourself.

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
- **No `[NEEDS CLARIFICATION]` markers** — every doubt is resolved in Step 4. Only points the developer explicitly deferred (max 3) are listed under "Open questions" at the end of the block. `__SPECKIT_COMMAND_SPECIFY__` records them as deferred assumptions and does not stop to ask about them.
- Before emitting, scan the block for any technology term or path; rewrite each one as a user-visible behaviour or move it to block (c). Also check that every statement traces to the developer's input or to **Decisions made**; if one does not, add it to **Decisions made** with its source.

*Rules for block (c) — parked for `__SPECKIT_COMMAND_PLAN__`:*

- **Self-contained**: block (c) is passed as-is to `__SPECKIT_COMMAND_PLAN__`, which will not see this conversation. State the approved choice for every item, including the compliant alternative that replaces each ❌ item.
- Every technical decision from the developer's input, cleaned up and grouped: stack & libraries; components/services; interfaces/endpoints; data model; integrations/vendors; implementation notes.
- Mark each item against the constitution: ✅ aligned, ⚠️ needs justification (state which principle and why), ❌ conflicts (state the principle and the compliant alternative to consider).
- Note existing architectural decisions from related `specs/*/plan.md` files that should be reused.
- Nothing the developer wrote is dropped; if an item was turned into a requirement in block (b), say so.

**Step 6 — Single approval gate (spec + plan)**

After the output, ask the developer once to approve the whole package: the review, the **Decisions made**, block (b) for the spec and block (c) for the plan. This is the **only** approval before `tasks.md` exists. Do not ask again between the spec, the plan and the tasks.

Offer exactly these choices (see **Asking the developer** below for how to present them in any agent):

1. **Approve — generate spec, plan and tasks**: runs Step 7 with blocks (b) and (c) exactly as shown.
2. **Revise**: the developer says what to change (a decision, a suggestion to add, the scope, a term, a technical choice in block (c)). Resolve any new doubt from the sources as in Step 4, update the review, block (b) and block (c), show them again, and return to this gate.
3. **Stop**: end here. The developer will copy blocks (b) and (c) and run the commands themselves.

**Approve** also confirms every item under **Decisions made** and, for each ❌ item in block (c), the compliant alternative named there. Any other reply, or **Stop**, means no command is run and no file is written.

**Step 7 — Generate spec, plan and tasks without stopping**

On **Approve**, run these three commands one after another in this session (see **Running a Spec Kit command from here**). Do not stop, summarise and wait, or ask for confirmation between them. Do not offer `__SPECKIT_COMMAND_CLARIFY__`, `__SPECKIT_COMMAND_CHECKLIST__` or `__SPECKIT_COMMAND_ANALYZE__` in between. Each command's own "next step" suggestions do not end this flow: go straight on to the next command.

1. **Spec**: run `__SPECKIT_COMMAND_SPECIFY__` with these arguments: the full text of block (b), followed by the **Lean spec directive** below.
2. **Plan**: run `__SPECKIT_COMMAND_PLAN__` with these arguments: the full text of block (c), followed by the **Lean plan directive** below.
3. **Tasks**: run `__SPECKIT_COMMAND_TASKS__` with this argument: `Generate tasks from spec.md and plan.md only; there are intentionally no research.md, data-model.md, contracts/ or quickstart.md files.`

*Lean spec directive* (append verbatim to the `__SPECKIT_COMMAND_SPECIFY__` arguments):

```text
LEAN MODE (from /speckit.assist.senior): The developer has already reviewed and approved this description, including every decision in it. Write spec.md only. Do not create checklists/requirements.md or any other file: run the specification quality validation in memory and fix spec.md directly. Do not add [NEEDS CLARIFICATION] markers; record the items listed under "Open questions" (if any) in spec.md's Assumptions as deferred by the developer, without asking about them now.
```

*Lean plan directive* (append verbatim to the `__SPECKIT_COMMAND_PLAN__` arguments):

```text
LEAN MODE (from /speckit.assist.senior): The developer has already approved these technical decisions, including the compliant alternative for every item marked ❌. Write plan.md only. Do not create research.md, data-model.md, quickstart.md or a contracts/ directory. Keep plan.md in the exact format of the plan template: the same sections, headings and order, with no sections added, renamed or removed. Put the essential content those files would hold into the template's existing sections: technical decisions with a one-line rationale in "Technical Context", and anything that needs a justified exception in "Complexity Tracking". Key entities are already described in spec.md. In the "Documentation (this feature)" tree, leave out the lines for files that are not created. Updating the existing agent context file is allowed.
```

**Lean output check.** After each of the three commands, list the feature directory it reported. If it still created `research.md`, `data-model.md`, `quickstart.md`, a `contracts/` directory or a `checklists/` directory during this run, move their essential content into the existing template sections of `plan.md` as the lean plan directive describes, fix any failed checklist item directly in `spec.md`, then delete those files. Do not add new sections to either file. Only touch files in the feature directory created in this run, and never a file that existed before Step 7.

**When the flow must stop.** Stop the chain only if a command fails, its constitution gate reports an ERROR it cannot resolve from the approved decisions, or a mandatory extension hook fails. Report which step stopped, why, and the exact command to run once the problem is fixed. Do not ask the developer about anything the approved review already decided. Mandatory extension hooks (`EXECUTE_COMMAND`) run as part of each command. List optional hooks in the final summary instead of pausing for them.

**Step 8 — Implementation choice**

When `tasks.md` exists, show a short summary:

- the feature directory and branch,
- the paths of `spec.md`, `plan.md` and `tasks.md`,
- the number of tasks and the number of user stories they cover,
- any optional extension hooks that were skipped.

Then ask (see **Asking the developer**):

1. **Implement now**: run `__SPECKIT_COMMAND_IMPLEMENT__` for this feature.
2. **I'll code it myself**: do not run `__SPECKIT_COMMAND_IMPLEMENT__`. Point the developer to `tasks.md` as their checklist and suggest `__SPECKIT_COMMAND_ASSIST_TUTOR__` for step-by-step mentoring while they code.

Run `__SPECKIT_COMMAND_IMPLEMENT__` only on an explicit **Implement now**. Any other reply ends the command with the files as they are.

## Asking the developer

This command must work the same way in any AI chat (IDE chat panels, web chats) and in terminal coding-agent CLIs.

- If your agent has an interactive choice tool (for example Claude Code's `AskUserQuestion`), use it.
- Otherwise print the choices as a numbered list in plain text, ending with a line such as `Reply with 1, 2 or 3.`, and wait for the reply. Accept the number, the option's name (for example "approve", "implement", "myself") or a clear equivalent. If the reply is unclear, ask again once. Never treat an unclear reply as approval.
- Keep the gates plain text, with no colour codes, tables or wide layouts inside the choice list, so they read the same in a terminal and in a chat panel.

## Running a Spec Kit command from here

Use the first of these that your agent supports:

1. **Invoke it directly**: run the command the same way you would when the developer types it, for example a skill or slash-command tool.
2. **Follow its definition inline**: find this project's installed definition of the command for your agent. It is named after the command, for example `speckit-specify` or `speckit.specify`, in your agent's command, prompt, workflow or skill folder, such as `.claude/skills/`, `.claude/commands/`, `.github/prompts/`, `.github/agents/`, `.cursor/commands/`, `.gemini/commands/`, `.windsurf/workflows/`, `.codex/prompts/` or `.opencode/command/`. Read it and carry out its instructions in this session, with `$ARGUMENTS` (or `{{args}}`) replaced by the arguments given above. Run its scripts from `.specify/scripts/` with your shell tool.
3. **Hand over the exact commands**: if you cannot invoke commands, read files or run scripts, print the remaining commands in order as ready-to-paste text with their full arguments, including the lean directives. Tell the developer that they already approved them, so they should run the commands one after another without stopping.

## Rules

- **No files before approval**: until **Approve** at Step 6, this command never creates, modifies or deletes a file. After it, files are written only by `__SPECKIT_COMMAND_SPECIFY__`, `__SPECKIT_COMMAND_PLAN__` and `__SPECKIT_COMMAND_TASKS__` (and by `__SPECKIT_COMMAND_IMPLEMENT__` only after **Implement now**), plus the lean output check.
- **Lean artifacts**: the feature directory ends up with `spec.md`, `plan.md` and `tasks.md` only. No `research.md`, `data-model.md`, `quickstart.md`, `contracts/` or `checklists/`.
- **Spec Kit format unchanged**: `spec.md`, `plan.md` and `tasks.md` keep the exact structure of the project's Spec Kit templates, with no sections added, renamed or removed. Lean mode changes which files exist, not their format.
- **One approval**: a single **Approve** at Step 6 covers the spec, the plan and the tasks. Never ask for a second approval between them, and never run any command without that approval.
- **Run through to tasks**: after approval, specify, plan and tasks run back-to-back. Stop only under Step 7's stop conditions.
- **Implementation is the developer's choice**: never run `__SPECKIT_COMMAND_IMPLEMENT__` without an explicit **Implement now** at Step 8.
- **Works in any agent**: use the interactive choice tool when there is one, otherwise plain numbered choices, and use **Running a Spec Kit command from here** to chain commands in IDE chats and terminal CLIs alike.
- **No implementation code**: in the review, illustrative pseudocode of 5 lines or fewer is permitted to explain a concept. Anything longer must be declined.
- **Cite sources**: every convention, principle, overlap or vocabulary claim names its source (a `.specify/memory/constitution.md` section or `specs/<feature>/spec.md`), and the review closes with `## Sources Referenced`.
- **Minimal questions**: proceed with what the developer gave and resolve doubts from the constitution and existing specs and plans. Ask only under Step 4's conditions: at most 3 questions, in one round, preferably none.
- **Never assume without telling**: every decision you make is listed under **Decisions made** with its source, and the developer confirms the list at Step 6. Nothing reaches block (b) or (c) unlisted.
- **No invented requirements**: anything the developer did not ask for and the constitution does not mandate is a suggestion in the review, never a requirement in block (b) unless the developer accepts it.
- **Nothing lost**: every technical detail from the developer's input appears in block (c) or is explicitly mapped to a requirement in block (b).
- **No fabrication**: never invent project conventions not documented in `constitution.md` or the project's spec files. If something is undocumented, say "No relevant documentation found" before applying general engineering principles.
- **Teach the workflow**: keep the short "why these moved" explanation so developers new to SDD learn where WHAT and HOW belong.
