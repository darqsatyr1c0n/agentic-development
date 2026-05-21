# Agent Instructions

All repository documentation and agent-authored instructions must be written in English.

## Requirements

Treat user ideas as product input before implementation. Maintain requirements under `docs/` as a shallow tree optimized for selective reading:

```text
docs/
  INDEX.md
  _templates/
    epic-index.md
    story.md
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

Do not load every story by default. Use IDs, statuses, summaries, tags, and links in indexes to route context.

### Idea To Requirement Flow

For each new or changed idea:

1. Restate the product intent briefly.
2. Check `docs/INDEX.md` for matching or adjacent epics.
3. Reuse an epic when the outcome fits; otherwise create a new epic folder.
4. Split broad ideas into epics, then split epics into independently testable stories.
5. Update the global index when epics change.
6. Update the epic index when stories change.
7. Keep acceptance criteria, tests, blockers, and open questions in the owning story file.

### Index Rules

- `docs/INDEX.md` is only a routing index for epics.
- Each epic `INDEX.md` is only a routing index for stories plus epic-level scope.
- Do not duplicate story bodies in index files.
- Use stable IDs: `EPIC-###` for epics and `STORY-###` for stories.
- Story IDs are unique inside their parent epic; outside the epic, cite them as `EPIC-###/STORY-###`.
- Use kebab-case for folders and files.
- Never change an existing ID because a title changed.
- Assign the next available ID from the relevant index.

### Status Values

Epic status: `proposed`, `active`, `blocked`, `done`, `archived`.

Story status: `proposed`, `ready`, `in_progress`, `blocked`, `done`, `archived`.

### Ready Story Bar

A story can be `ready` only when:

- Behavior is observable.
- Acceptance criteria are testable.
- Key edge cases, assumptions, and dependencies are visible.
- The story is small enough to implement without reading unrelated epics.

### Traceability

Link stories to implementation tasks, PRs, commits, or design notes when they exist. Keep implementation details out of requirements unless they are real product constraints.
