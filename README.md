# speckit-assist-ask

A [Spec Kit](https://github.com/github/spec-kit) extension that assists in onboarding developers into SDD projects using specs directory and project constitution as knowledge base

## How It Works

`/speckit.assist.ask` lets developers query the project's specifications and constitution:

- Ask about features and implementation details
- Query architectural decisions and rationale
- Get onboarding guidance based on actual project patterns

## `/speckit.assist.senior` — turn an implementation plan into a good spec input

Developers new to Spec-Driven Development often describe a feature as an implementation plan: classes, endpoints, libraries, tables, steps. `/speckit.specify` needs a feature description instead (*what* users need and *why*), so a plan pasted straight into it produces weak or inconsistent specs.

`/speckit.assist.senior` sits **before** `/speckit.specify` and acts like a senior engineer on the project:

1. **Reviews** the plan against `.specify/memory/constitution.md` and the existing `specs/*/spec.md` (and related `plan.md`). It flags constitution conflicts, overlap with existing features, missing scenarios, edge cases, failure handling, permissions, non-functional needs, unclear scope and risky assumptions, and cites the source of each finding.
2. **Decides from the project, asks only when it must**: it goes ahead with what you gave it. Doubts are settled from the constitution and from how existing specs and plans already work, or with a sensible default. It asks only when nothing in the project answers a doubt and a wrong guess would change the feature or put personal data at risk. That is at most 3 questions in one round, and usually none. Nothing is decided silently: every decision is listed with its source, and you confirm or change the list at the end.
3. **Rewrites** the plan into:
   - **a. Review summary**: strengths, gaps, suggestions (not included unless you accept them), and **Decisions made**: every decision with its source (`developer`, `constitution`, `spec`, or `default`).
   - **b. Ready for /speckit.specify**: one self-contained, technology-agnostic block (problem, actors, prioritised user scenarios with acceptance criteria, functional requirements, key entities, edge cases, measurable success criteria, constraints, out of scope, related features), written in the project's own vocabulary.
   - **c. Parked for /speckit.plan**: every technical decision from your plan, checked against the constitution (✅ / ⚠️ / ❌). Nothing you wrote is lost.
   - **d. Next step**: the exact commands to run.
4. **One approval for spec and plan**: you choose **Approve** (confirms the decisions, block b and block c), **Revise** (tell it what to change, including any decision) or **Stop** (copy the blocks yourself). This is the only approval before the tasks exist.
5. **Runs through to tasks**: on Approve, it runs `/speckit.specify` with block b, `/speckit.plan` with block c and `/speckit.tasks` one after another, without stopping in between.
6. **Lean output**: the feature directory gets only `spec.md`, `plan.md` and `tasks.md`. No `research.md`, `data-model.md`, `quickstart.md`, `contracts/` or `checklists/`. All three files keep the standard Spec Kit template format, with no sections added or removed. Technical decisions go into the plan's existing Technical Context section, and key entities are already in the spec.
7. **You choose who codes**: once `tasks.md` is ready, pick **Implement now** (runs `/speckit.implement`) or **I'll code it myself** (use `tasks.md` as your checklist, with `/speckit.assist.tutor` for mentoring).

The command writes nothing before you approve. After that, files are written only by the Spec Kit commands it runs.

**Works in any agent, in chat or in the terminal.** In agents with an interactive choice tool (such as Claude Code), the choices are clickable. Elsewhere, including IDE chat panels and terminal CLIs, they are a plain numbered list: reply with the number or the option name. If the agent can't invoke another command directly, it follows that command's installed definition (for example `.claude/skills/`, `.github/prompts/`, `.gemini/commands/`) inline. If it can't do that either, it prints the remaining commands ready to paste.

**When to use it**: whenever you're about to run `/speckit.specify` and what you have is a technical plan, a ticket full of implementation notes, or a rough idea you're unsure how to phrase.

```text
developer's plan ──► /speckit.assist.senior ──► review + block b + block c ──► [Approve once]
   ──► /speckit.specify ──► /speckit.plan <block c> ──► /speckit.tasks ──► [Implement now | I'll code it myself]
```

### Example

Input (in Claude Code, commands are invoked as `/speckit-assist-senior`):

```text
/speckit.assist.senior I want to add appointment reminders. Plan:
- Create a ReminderService class in app/reminders/service.py
- Use Celery with a Redis broker to schedule a task 24h before each appointment
- Send SMS through Twilio with "Hi {name}, reminder of your {appointment_type} with Dr {clinician} tomorrow at {time} at {clinic}"
- Add POST /api/reminders and GET /api/reminders/{patient_id} endpoints
- New table reminders (id, appointment_id, sent_at, status, twilio_sid)
- React: add an "SMS reminders" toggle on the settings page
```

Output (abridged):

```text
a. Review summary
- Gaps found:
  - The message text reveals the appointment type and the clinician. Constitution §I allows
    only date, time and clinic name.
  - Celery and Redis are new infrastructure. §IV requires the existing job runner
    (specs/001-patient-accounts/plan.md).
  - The "SMS reminders" toggle should be a channel in the existing Contact preferences
    (001-patient-accounts FR-002), not a separate setting.
  - The plan doesn't say what happens on cancel or reschedule (002-appointment-booking US2).

b. Ready for /speckit.specify
  Patients receive an automatic appointment reminder 24 hours before each Booked
  Appointment, by email and/or text message according to their Contact preferences,
  so they are less likely to miss it.
  USER SCENARIOS: P1 email reminder, P2 text-message reminder, P3 reminder history …
  RELATED FEATURES: 001-patient-accounts (extends Contact preferences),
                    002-appointment-booking (reuses Appointment statuses) …

c. Parked for /speckit.plan
  ❌ Celery + Redis: conflicts with §IV. Use the existing job runner with run_at.
  ❌ Twilio called directly: conflicts with §V. Put it behind the NotificationAdapter.
  ⚠️ twilio_sid column: rename to a provider-neutral provider_message_id.

d. What happens on Approve
  /speckit.specify → /speckit.plan → /speckit.tasks, back-to-back
  (only spec.md, plan.md and tasks.md are written)

How would you like to proceed?  1. Approve   2. Revise   3. Stop

… after tasks.md is generated …

Tasks ready: specs/004-appointment-reminders/tasks.md (18 tasks, 3 user stories)
Who implements it?  1. Implement now   2. I'll code it myself
```

## Requirements 

- Spec Kit >= 0.9.0 (Mandatory)
- Git >= 2.0.0

