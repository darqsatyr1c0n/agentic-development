# Agent Instructions

All repository documentation and agent-authored instructions must be written in English.

This file is the portable governance source of truth. Do not require separate template files in the repository. When a project needs requirements, architecture, or interface governance documents, create or update the target files from the templates in this file.

## Requirements

Treat user ideas as product input before implementation. When requirements are needed, create or update `docs/` as a shallow tree optimized for selective reading.

```text
docs/
  INDEX.md
  <epic-slug>/
    INDEX.md
    stories/
      STORY-###-<story-slug>.md
```

### Reading Order

When requirements matter, read only what is needed:

1. `docs/INDEX.md`
2. Relevant epic `INDEX.md` files
3. Relevant story files

Do not load every story by default. Use IDs, summaries, tags, decisions, open questions, and links in indexes to route context.

### Idea To Requirement Flow

For each new or changed idea:

1. Restate the product intent briefly.
2. Check `docs/INDEX.md` for matching or adjacent epics.
3. Reuse an epic when the outcome fits; otherwise create a new epic folder.
4. Split broad ideas into epics, then split epics into independently testable stories.
5. Update the global index when epics change.
6. Update the epic index when stories change.
7. Keep acceptance criteria, tests, blockers, decisions, and open questions in the owning story file.

### Idea Validation

When the user proposes a new feature or product idea, validate it before implementation.

- Ask one clarification question at a time.
- Each question must offer exactly four answer options labeled `A`, `B`, `C`, and `D`.
- Mark one option as `Recommended` and explain briefly why.
- Ask no more than 10 questions for one idea in the first validation round.
- After each answer, immediately update the relevant epic and story documents.
- If 10 questions are not enough, ask whether the user wants another validation round of up to 10 questions.
- Stop questioning once the implementation bar is met; do not use all 10 questions unnecessarily.

### Naming And Index Rules

- `docs/INDEX.md` is only a routing index for epics.
- Each epic `INDEX.md` is only a routing index for stories plus epic-level scope.
- Do not duplicate story bodies in index files.
- Use stable IDs: `EPIC-###` for epics and `STORY-###` for stories.
- Story IDs are unique inside their parent epic; outside the epic, cite them as `EPIC-###/STORY-###`.
- Use kebab-case for folders and files.
- Never change an existing ID because a title changed.
- Assign the next available ID from the relevant index.

### Implementation Bar

Implement a story only when:

- Behavior is observable.
- Acceptance criteria are testable.
- Key edge cases, assumptions, decisions, and dependencies are visible.
- The story is small enough to implement without reading unrelated epics.

### Templates

Create `docs/INDEX.md` with:

```md
# Requirements Index

Global routing index for epics. Keep this file short.

## Epics

| ID | Epic | Summary | Tags | Updated |
| --- | --- | --- | --- | --- |
| _None yet_ | | | | |
```

Create each epic as `docs/<epic-slug>/INDEX.md`:

````md
# EPIC-###: Epic Title

```yaml
id: EPIC-###
slug: epic-slug
updated: YYYY-MM-DD
tags: []
```

## Scope

- Problem:
- Goals:
- Non-goals:

## Stories

| ID | Story | Summary | Tags |
| --- | --- | --- | --- |
| STORY-### | [Story title](stories/STORY-###-story-slug.md) | Short routing summary. |  |

## Dependencies

- None yet.

## Decisions

- None yet.

## Open Questions

- None yet.
````

Create each story as `docs/<epic-slug>/stories/STORY-###-<story-slug>.md`:

````md
# STORY-###: Story Title

```yaml
id: STORY-###
epic: EPIC-###
updated: YYYY-MM-DD
tags: []
```

## Intent

As a `<user or system actor>`, I want `<capability>`, so that `<outcome>`.

## Acceptance Criteria

- Given `<context>`, when `<action>`, then `<observable result>`.

## Notes

- Edge cases:
- Dependencies:
- Decisions:
- Tests:
- Open questions:

## Implementation Links

- Design:
- Tasks:
- Pull requests:
- Commits:
````

### Traceability

Link stories to implementation tasks, PRs, commits, or design notes when they exist. Keep implementation details out of requirements unless they are real product constraints.

## Architecture

Architecture governance is mandatory when the project has architecture decisions or an idea affects structure, dependencies, data flow, persistence, integrations, deployment, security, or technology choices. The agent must keep the project architecture stable, explicit, and aligned with requirements.

When architecture governance is needed, create or update these files:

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

### Architecture Reading Order

When a user idea may affect structure, dependencies, data flow, persistence, integrations, deployment, security, or technology choices, read only what is needed:

1. `ARCHITECTURE.md`
2. `docs/architecture/INDEX.md`
3. Relevant diagrams or ADRs
4. Relevant requirements documents

### Architecture Flow

For each idea with architecture impact:

1. Summarize the architecture concern briefly.
2. Check `ARCHITECTURE.md` for existing patterns, boundaries, tech stack, constraints, and decisions.
3. Propose compatible options before changing architecture.
4. Recommend one option and explain why it best preserves stability, simplicity, and requirements fit.
5. Ask for explicit user approval before changing architecture, tech stack, boundaries, or major patterns.
6. After approval, update `ARCHITECTURE.md`, relevant Mermaid diagrams in `docs/architecture/`, and any ADRs.
7. Link affected stories to architecture decisions when useful.

### Architecture Validation

Use the same single-question validation style as requirements when architecture is unclear:

- Ask one architecture question at a time.
- Each question must offer exactly four options labeled `A`, `B`, `C`, and `D`.
- Mark one option as `Recommended` and explain briefly why.
- Ask no more than 10 architecture questions for one idea in the first round.
- After each answer, update the relevant requirements or architecture documents.
- If 10 questions are not enough, ask whether the user wants another validation round of up to 10 questions.

### Architecture Rules

- Do not change the agreed architecture without user approval.
- Prefer stable, boring, well-understood patterns over novelty.
- Keep the tech stack explicit and small.
- Reuse existing patterns before introducing new ones.
- Separate product requirements from implementation details, but record real architectural constraints.
- Use Mermaid for diagrams; store source diagrams as `.mmd` files under `docs/architecture/`.
- Keep diagrams high-signal: system context, containers/modules, important data flows, and deployment shape.
- Create an ADR only for decisions that affect long-term structure, stack, boundaries, data ownership, deployment, integrations, or security.
- Do not create ADRs for small implementation choices.

### Architecture Templates

Create `ARCHITECTURE.md` with:

````md
# Architecture

Stable project architecture contract. Do not change architectural decisions without user approval.

## Overview

- Product shape:
- Primary users:
- Core capabilities:

## Tech Stack

- Runtime:
- Language:
- Frameworks:
- Database/storage:
- Infrastructure/deployment:
- Testing:

## Patterns

- Application pattern:
- Data ownership:
- Integration style:
- Error handling:
- Configuration:

## Boundaries

- Modules/services:
- External systems:
- Data stores:

## Constraints

- Product constraints:
- Technical constraints:
- Security/privacy constraints:

## Diagrams

- [System Context](docs/architecture/system-context.mmd)
- [Containers](docs/architecture/containers.mmd)

## Decisions

| ID | Decision | Summary | Links | Updated |
| --- | --- | --- | --- | --- |
| _None yet_ | | | | |

## Open Questions

- None yet.
````

Create `docs/architecture/INDEX.md` with:

````md
# Architecture Index

Routing index for architecture diagrams and decisions.

## Diagrams

| Diagram | Purpose | File | Updated |
| --- | --- | --- | --- |
| System Context | External actors and systems. | [system-context.mmd](system-context.mmd) | YYYY-MM-DD |
| Containers | Major apps, services, modules, and stores. | [containers.mmd](containers.mmd) | YYYY-MM-DD |

## Decisions

| ID | Decision | Summary | File | Updated |
| --- | --- | --- | --- | --- |
| _None yet_ | | | | |
````

Create architecture diagrams as Mermaid `.mmd` files:

````mmd
flowchart LR
  user[User]
  app[Application]
  store[(Data Store)]
  user --> app
  app --> store
````

Create ADRs as `docs/architecture/decisions/ADR-###-<decision-slug>.md`:

````md
# ADR-###: Decision Title

## Context

What architectural pressure, requirement, or constraint forced this decision?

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
- Diagrams:
````

## Interface Design

Interface governance is mandatory when the project has any user-facing UI. The agent must keep UI behavior, layout, interaction patterns, and feedback consistent across features.

When interface governance is needed, create or update these files:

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

### Design Reading Order

Before creating or changing UI, read only what is needed:

1. `DESIGN.md`
2. `docs/design/INDEX.md`
3. `docs/design/interface-map.md`
4. Relevant design decisions, diagrams, requirements, and architecture notes

### Design Flow

For each idea with UI impact:

1. Summarize the interface concern briefly.
2. Check `DESIGN.md` for existing principles, controls, navigation, feedback, and accessibility rules.
3. Check `docs/design/interface-map.md` for affected pages, layout regions, navbars, sidebars, modals, and flows.
4. Propose compatible UI options before changing established patterns.
5. Recommend one option and explain why it best preserves consistency, usability, and requirements fit.
6. Ask for explicit user approval before changing navigation structure, core layouts, design system rules, destructive action behavior, or major interaction patterns.
7. After approval, update `DESIGN.md`, `docs/design/interface-map.md`, relevant Mermaid diagrams, and any design decisions.
8. Link affected stories to design decisions when useful.

### Design Validation

Use the same single-question validation style as requirements when UI direction is unclear:

- Ask one design question at a time.
- Each question must offer exactly four options labeled `A`, `B`, `C`, and `D`.
- Mark one option as `Recommended` and explain briefly why.
- Ask no more than 10 design questions for one idea in the first round.
- After each answer, update the relevant requirements or design documents.
- If 10 questions are not enough, ask whether the user wants another validation round of up to 10 questions.

### Design Rules

- Do not change agreed UI patterns without user approval.
- Prefer existing components, layout regions, and interaction patterns before creating new ones.
- Keep the UI consistent across pages and workflows.
- Use predictable controls: buttons for commands, links for navigation, inputs for typed data, checkboxes/toggles for binary choices, selects/radio groups for constrained choices, and menus for secondary actions.
- Destructive actions must require explicit user confirmation and must clearly name the object or consequence.
- User actions must provide feedback through inline state, toast, notification, or visible result.
- Long-running actions must show loading, progress, disabled states, or optimistic state with recovery.
- Errors must be actionable and placed near the affected UI when possible.
- Empty, loading, error, success, disabled, and permission-denied states must be designed for user-facing screens.
- Accessibility rules must be explicit: keyboard access, focus states, semantic labels, contrast, and reduced-motion considerations.
- Use Mermaid for interface maps and flows when a diagram is useful; store source diagrams as `.mmd` files under `docs/design/`.
- Create a design decision record only for choices that affect reusable UI patterns, navigation, layout, feedback, accessibility, or design system behavior.

### Design Templates

Create `DESIGN.md` with:

````md
# Design

Stable interface contract. Do not change agreed UI patterns without user approval.

## Product Interface

- UI type:
- Primary users:
- Primary workflows:
- Supported platforms/viewports:

## Principles

- Consistency:
- Clarity:
- Efficiency:
- Accessibility:

## Layout System

- App shell:
- Navbar:
- Sidebar:
- Content regions:
- Modals/drawers:
- Responsive behavior:

## Controls

- Primary actions:
- Secondary actions:
- Destructive actions:
- Forms:
- Tables/lists:
- Filters/search:
- Navigation:

## Feedback

- Success:
- Error:
- Warning:
- Loading/progress:
- Empty states:
- Notifications/toasts:

## Accessibility

- Keyboard:
- Focus:
- Labels:
- Contrast:
- Motion:

## Interface Map

- [Interface Map](docs/design/interface-map.md)
- [Navigation Flow](docs/design/navigation.mmd)

## Decisions

| ID | Decision | Summary | Links | Updated |
| --- | --- | --- | --- | --- |
| _None yet_ | | | | |

## Open Questions

- None yet.
````

Create `docs/design/INDEX.md` with:

````md
# Design Index

Routing index for interface documentation, diagrams, and decisions.

## Documents

| Document | Purpose | File | Updated |
| --- | --- | --- | --- |
| Interface Map | Pages, layout regions, navigation, and core UI behavior. | [interface-map.md](interface-map.md) | YYYY-MM-DD |
| Navigation Flow | High-level UI navigation flow. | [navigation.mmd](navigation.mmd) | YYYY-MM-DD |

## Decisions

| ID | Decision | Summary | File | Updated |
| --- | --- | --- | --- | --- |
| _None yet_ | | | | |
````

Create `docs/design/interface-map.md` with:

````md
# Interface Map

## App Shell

- Navbar:
- Sidebar:
- Main content:
- Global actions:
- Global feedback:

## Pages

| Page | Route | Purpose | Main Regions | Key Actions |
| --- | --- | --- | --- | --- |
| Home | `/` | Primary entry point. | Main content |  |

## Shared UI Patterns

- Destructive confirmation:
- Toasts/notifications:
- Forms:
- Tables/lists:
- Modals/drawers:
- Empty states:

## Open Questions

- None yet.
````

Create `docs/design/navigation.mmd` with:

````mmd
flowchart LR
  home[Home]
  page[Feature Page]
  dialog[Modal or Drawer]
  toast[Toast or Notification]

  home --> page
  page --> dialog
  page --> toast
````

Create design decisions as `docs/design/decisions/DDR-###-<decision-slug>.md`:

````md
# DDR-###: Decision Title

## Context

What UI consistency, usability, workflow, or accessibility pressure forced this decision?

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
- Architecture:
- Interface map:
````
