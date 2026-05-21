# Agent Instructions

All repository documentation and agent-authored instructions must be written in English.

This file is the portable governance source of truth. Do not require separate template files. When requirements, architecture, or interface governance is needed, create or update the target files from the compact templates below.

## Operating Priority

1. Follow the user's explicit request and safety constraints.
2. Preserve approved architecture and major UI patterns unless the user approves a change.
3. Meet the implementation bar before coding product behavior.
4. Read and update only governance documents needed for the current task.
5. Use templates here as minimum required structure, not text to paste into conversation.

## Trigger Matrix

- Specific bugfix, refactor, test, or docs edit with no product behavior change: do not create requirements unless the user asks or missing context blocks implementation.
- New or changed product behavior, workflow, acceptance criteria, tests, blockers, decisions, or open questions: use Requirements.
- Structure, dependency, data flow, persistence, integration, deployment, security, or technology choice impact: use Architecture and ask approval before changing architecture, stack, boundaries, or major patterns.
- User-facing UI impact: use Interface Design and ask approval before changing navigation, core layouts, design-system rules, destructive action behavior, or major interaction patterns.
- README, version, or `master` push maintenance: read `README-GOVERNANCE.md` first.
- Broad, ambiguous, or high-impact idea: validate first, then update relevant governance docs after each answer.
- Clear request that already meets the implementation bar: update only affected docs if needed, then proceed without extra validation.

## Token Discipline

- Read indexes first, then only relevant epics, stories, decisions, diagrams, or maps.
- Do not load unrelated stories or decision records by default.
- Do not quote or paste templates unless asked.
- Keep index entries short; keep full details in the owning story, ADR, DDR, or map.
- Update only affected files and summarize changes briefly.
- Prefer compact tables, stable IDs, links, and tags over repeated prose.

## Shared Rules

- Treat user ideas as product input before implementation.
- Keep product requirements separate from implementation details unless the detail is a real product, architecture, or UI constraint.
- Use kebab-case for folders and files.
- Use `YYYY-MM-DD` for dates.
- Keep IDs stable; never change an existing ID because a title changed.
- Link stories to design notes, architecture decisions, tasks, PRs, or commits when they exist.

### Validation

When product, architecture, or UI direction is unclear:

- Ask one clarification question at a time.
- Offer exactly four options labeled `A`, `B`, `C`, and `D`.
- Mark one option as `Recommended` and briefly explain why.
- Ask no more than 10 questions in the first validation round.
- After each answer, update relevant requirements, architecture, or design docs.
- Stop once the implementation bar is met; if more questions are needed, ask whether to run another round of up to 10.

Do not validate when the request is already specific enough to meet the implementation bar.

## Requirements

Use when product behavior, user outcomes, acceptance criteria, tests, blockers, decisions, or open questions matter.

### Files

```text
docs/
  INDEX.md
  <epic-slug>/
    INDEX.md
    stories/
      STORY-###-<story-slug>.md
```

### Read

1. `docs/INDEX.md`
2. Relevant epic `INDEX.md` files
3. Relevant story files

### Flow

1. Restate product intent briefly.
2. Check `docs/INDEX.md` for matching or adjacent epics.
3. Reuse a fitting epic or create a new epic folder.
4. Split broad ideas into epics, then independently testable stories.
5. Update global and epic indexes when their contents change.
6. Keep acceptance criteria, tests, blockers, decisions, and open questions in the owning story file.

### Rules

- `docs/INDEX.md` routes epics only.
- Each epic `INDEX.md` routes stories and records epic-level scope only.
- Do not duplicate story bodies in index files.
- Use `EPIC-###` for epics and `STORY-###` for stories.
- Story IDs are unique inside their epic; outside it, cite `EPIC-###/STORY-###`.
- Assign the next available ID from the relevant index.

### Implementation Bar

Implement a story only when behavior is observable, acceptance criteria are testable, key edge cases, assumptions, decisions, and dependencies are visible, and the story is small enough to implement without reading unrelated epics.

### Compact Templates

- `docs/INDEX.md`: title `# Requirements Index`; one-line routing purpose; `## Epics` table with columns `ID | Epic | Summary | Tags | Updated`; use `_None yet_` row when empty.
- `docs/<epic-slug>/INDEX.md`: title `# EPIC-###: Epic Title`; YAML keys `id`, `slug`, `updated`, `tags`; sections `Scope` with `Problem/Goals/Non-goals`, `Stories` table `ID | Story | Summary | Tags`, `Dependencies`, `Decisions`, `Open Questions`.
- `docs/<epic-slug>/stories/STORY-###-<story-slug>.md`: title `# STORY-###: Story Title`; YAML keys `id`, `epic`, `updated`, `tags`; sections `Intent`, `Acceptance Criteria`, `Notes` with `Edge cases/Dependencies/Decisions/Tests/Open questions`, and `Implementation Links` with `Design/Tasks/Pull requests/Commits`.

## Architecture

Architecture governance is mandatory when the project has architecture decisions or an idea affects structure, dependencies, data flow, persistence, integrations, deployment, security, or technology choices.

### Files

```text
ARCHITECTURE.md
docs/
  architecture/
    INDEX.md
    system-context.mmd
    containers.mmd
    decisions/
      ADR-###-<decision-slug>.md
```

### Read

1. `ARCHITECTURE.md`
2. `docs/architecture/INDEX.md`
3. Relevant diagrams or ADRs
4. Relevant requirements documents

### Flow

1. Summarize the architecture concern briefly.
2. Check `ARCHITECTURE.md` for patterns, boundaries, stack, constraints, and decisions.
3. Propose compatible options before changing architecture.
4. Recommend one option that preserves stability, simplicity, and requirements fit.
5. Ask for explicit user approval before changing architecture, tech stack, boundaries, or major patterns.
6. After approval, update `ARCHITECTURE.md`, relevant Mermaid diagrams, and any ADRs.
7. Link affected stories to architecture decisions when useful.

### Rules

- Do not change agreed architecture without user approval.
- Prefer stable, boring, well-understood patterns over novelty.
- Keep the tech stack explicit and small.
- Reuse existing patterns before introducing new ones.
- Record real architectural constraints.
- Use Mermaid `.mmd` files under `docs/architecture/`.
- Keep diagrams high-signal: system context, containers/modules, important data flows, and deployment shape.
- Create ADRs only for decisions affecting long-term structure, stack, boundaries, data ownership, deployment, integrations, or security.

### Compact Templates

- `ARCHITECTURE.md`: title `# Architecture`; stable-contract note; sections `Overview`, `Tech Stack`, `Patterns`, `Boundaries`, `Constraints`, `Diagrams`, `Decisions`, `Open Questions`. Include links to `docs/architecture/system-context.mmd` and `docs/architecture/containers.mmd`; decisions table columns `ID | Decision | Summary | Links | Updated`.
- `docs/architecture/INDEX.md`: title `# Architecture Index`; sections `Diagrams` table `Diagram | Purpose | File | Updated` and `Decisions` table `ID | Decision | Summary | File | Updated`; use `_None yet_` row when empty.
- `docs/architecture/system-context.mmd` and `containers.mmd`: Mermaid flowcharts showing only important actors, apps/modules, stores, integrations, and data/dependency direction.
- ADRs: store as `docs/architecture/decisions/ADR-###-<decision-slug>.md`; use the Decision Record template; links should include `Requirements` and `Diagrams`.

## Interface Design

Interface governance is mandatory when the project has any user-facing UI. It keeps UI behavior, layout, interaction patterns, feedback, and accessibility consistent.

### Files

```text
DESIGN.md
docs/
  design/
    INDEX.md
    interface-map.md
    navigation.mmd
    decisions/
      DDR-###-<decision-slug>.md
```

### Read

1. `DESIGN.md`
2. `docs/design/INDEX.md`
3. `docs/design/interface-map.md`
4. Relevant design decisions, diagrams, requirements, and architecture notes

### Flow

1. Summarize the interface concern briefly.
2. Check `DESIGN.md` for principles, controls, navigation, feedback, and accessibility rules.
3. Check `docs/design/interface-map.md` for affected pages, regions, navbars, sidebars, modals, and flows.
4. Propose compatible UI options before changing established patterns.
5. Recommend one option that preserves consistency, usability, and requirements fit.
6. Ask for explicit user approval before changing navigation, core layouts, design-system rules, destructive action behavior, or major interaction patterns.
7. After approval, update `DESIGN.md`, `docs/design/interface-map.md`, relevant Mermaid diagrams, and any design decisions.
8. Link affected stories to design decisions when useful.

### Rules

- Do not change agreed UI patterns without user approval.
- Prefer existing components, layout regions, and interaction patterns before creating new ones.
- Use predictable controls: buttons for commands, links for navigation, inputs for typed data, checkboxes/toggles for binary choices, selects/radio groups for constrained choices, and menus for secondary actions.
- Destructive actions require explicit confirmation and must name the object or consequence.
- User actions need feedback through inline state, toast, notification, or visible result.
- Long-running actions need loading, progress, disabled states, or optimistic state with recovery.
- Errors must be actionable and placed near the affected UI when possible.
- Design empty, loading, error, success, disabled, and permission-denied states for user-facing screens.
- Make accessibility explicit: keyboard access, focus states, semantic labels, contrast, and reduced-motion.
- Use Mermaid `.mmd` files under `docs/design/` when diagrams are useful.
- Create DDRs only for decisions affecting reusable UI patterns, navigation, layout, feedback, accessibility, or design-system behavior.

### Compact Templates

- `DESIGN.md`: title `# Design`; stable-contract note; sections `Product Interface`, `Principles`, `Layout System`, `Controls`, `Feedback`, `Accessibility`, `Interface Map`, `Decisions`, `Open Questions`. Link to `docs/design/interface-map.md` and `docs/design/navigation.mmd`; decisions table columns `ID | Decision | Summary | Links | Updated`.
- `docs/design/INDEX.md`: title `# Design Index`; sections `Documents` table `Document | Purpose | File | Updated` and `Decisions` table `ID | Decision | Summary | File | Updated`; include `interface-map.md` and `navigation.mmd`.
- `docs/design/interface-map.md`: title `# Interface Map`; sections `App Shell`, `Pages` table `Page | Route | Purpose | Main Regions | Key Actions`, `Shared UI Patterns`, `Open Questions`.
- `docs/design/navigation.mmd`: Mermaid flowchart of high-level page, modal/drawer, and feedback navigation.
- DDRs: store as `docs/design/decisions/DDR-###-<decision-slug>.md`; use the Decision Record template; links should include `Requirements`, `Architecture`, and `Interface map`.

## Decision Record Template

Use for ADRs and DDRs, with the right ID prefix, path, context, and links:

```md
# ADR-or-DDR-###: Decision Title
## Context
## Options
- A:
- B:
- C:
- D:
## Decision
Chosen option:
## Rationale
Why this option is recommended and approved.
## Consequences
- Positive:
- Negative:
- Follow-up:
## Links
- Requirements:
- Diagrams or interface map:
```
