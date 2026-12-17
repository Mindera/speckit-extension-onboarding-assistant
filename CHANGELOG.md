# Changelog

## 1.2.0 (2026-12-17)

- Add `/speckit.assist.senior` command that reviews an implementation-style plan against the constitution and existing specs, rewrites it into a self-contained, technology-agnostic `/speckit.specify` input, resolves doubts from the constitution and existing specs and plans instead of interviewing the developer (at most 3 questions, only when nothing in the project answers a high-impact doubt; every decision is listed with its source for the developer to confirm), parks the technical decisions for `/speckit.plan`, and hands off to `/speckit.specify` only after the developer approves.

## 1.1.0 (2026-06-25)

- Add `/speckit.assist.tutor` command to guide new developers through tasks with mentoring, design patterns, and feedback without generating code.

## 1.0.0 (2026-06-11)

- Add `/speckit.assist.ask` command for answering developer questions about features, architecture, and rationale using the specs directory and project constitution
