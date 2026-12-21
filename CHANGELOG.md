# Changelog

## 1.2.1 (2026-12-21)

- `/speckit.assist.senior` now asks for one approval that covers both the spec and the plan. It then runs `/speckit.specify`, `/speckit.plan` and `/speckit.tasks` one after another without stopping.
- Lean artifacts: the feature directory gets only `spec.md`, `plan.md` and `tasks.md`. No `research.md`, `data-model.md`, `quickstart.md`, `contracts/` or `checklists/` are kept. `spec.md`, `plan.md` and `tasks.md` keep the standard Spec Kit template format; the essential content goes into the plan's existing sections.
- After `tasks.md` is ready, the developer chooses **Implement now** (runs `/speckit.implement`) or **I'll code it myself** (points to `tasks.md` and `/speckit.assist.tutor`).
- Works in any AI chat and in terminal agent CLIs. It uses the agent's choice tool when there is one and numbered plain-text choices otherwise. It chains commands by invoking them directly, by following their installed definitions inline, or by printing ready-to-paste commands.

## 1.2.0 (2026-12-17)

- Add `/speckit.assist.senior` command that reviews an implementation-style plan against the constitution and existing specs, rewrites it into a self-contained, technology-agnostic `/speckit.specify` input, resolves doubts from the constitution and existing specs and plans instead of interviewing the developer (at most 3 questions, only when nothing in the project answers a high-impact doubt; every decision is listed with its source for the developer to confirm), parks the technical decisions for `/speckit.plan`, and hands off to `/speckit.specify` only after the developer approves.

## 1.1.0 (2026-06-25)

- Add `/speckit.assist.tutor` command to guide new developers through tasks with mentoring, design patterns, and feedback without generating code.

## 1.0.0 (2026-06-11)

- Add `/speckit.assist.ask` command for answering developer questions about features, architecture, and rationale using the specs directory and project constitution
