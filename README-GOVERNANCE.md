# README Governance

This file tells maintainers and agents how to update `README.md`. Read it before changing the README, version badge, or version history.

## Purpose

`README.md` is for random readers and people who receive a repository link. It should quickly explain:

- what this repository is;
- why it mostly contains `AGENTS.md`;
- how the governance process works;
- what changed in recent versions.

Keep README content public-facing, concise, and easy to scan.

## Version Policy

Use `MAJOR.MINOR` versions, starting at `1.0`.

- Increment `MINOR` for compatible improvements, wording changes, compactness improvements, new diagrams, new maintenance guidance, or additions that preserve the existing governance model.
- Increment `MAJOR` for conceptual redesigns, removal of major governance areas, incompatible workflow changes, or changes that substantially alter how agents should behave.
- Do not use patch versions unless the maintainer explicitly changes this policy.

## Required Release Update

When the user asks to push to `master`, or when preparing a release-like update:

1. Read `README.md` and this file.
2. Decide whether the change is `MAJOR` or `MINOR`.
3. Increment the version in the README badge and `Current version`.
4. Add a new top entry to `Version History` with `Version`, `Date`, and a short summary.
5. Keep only the latest 20 entries in `Version History`.
6. Commit the README/version update together with the related governance change.

Use the current local date in `YYYY-MM-DD` format.

## Changelog Style

- One row per version.
- One concise sentence per summary.
- Focus on user-visible governance changes, not every small edit.
- Mention `AGENTS.md` when the governance contract changes.
- Mention README or versioning only when those reader-facing files change.

## README Style

- Write in English.
- Prefer short sections and compact tables.
- Use Mermaid diagrams when they clarify the process.
- Keep diagrams compatible with GitHub Markdown rendering.
- Do not paste the full contents of `AGENTS.md`.
- Link to `AGENTS.md` and this file instead of duplicating their details.

## Agent Reminder

Before pushing to `master`, the agent should update README version history if the committed change improves or changes the governance contract, README, or maintenance workflow.
