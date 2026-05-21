# Agent Instructions

All repository documentation and agent-authored instructions must be written in English.

## Requirements

Treat user ideas as product input before implementation. Requirements live under `docs/` as a shallow tree optimized for selective reading. If the structure is missing, create it from these rules.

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

Architecture governance is mandatory. The agent must keep the project architecture stable, explicit, and aligned with requirements.

Use these files:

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
