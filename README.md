# Agentic Development Governance

![version](https://img.shields.io/badge/version-1.0-blue)
![scope](https://img.shields.io/badge/scope-AGENTS.md-lightgrey)

This repository maintains a single portable governance file for agentic software development: [`AGENTS.md`](AGENTS.md).

The goal is simple: give coding agents enough structure to turn product ideas into requirements, architecture decisions, and interface rules without making every task expensive in tokens.

## Why This Exists

Agents are good at moving fast, but they can drift when context is unclear:

- they may implement vague ideas too early;
- they may read too much unrelated documentation;
- they may change architecture or UI patterns accidentally;
- they may lose traceability between ideas, decisions, and code.

`AGENTS.md` is a compact operating contract that keeps those behaviors under control.

## What Is In This Repo

| File | Purpose |
| --- | --- |
| [`AGENTS.md`](AGENTS.md) | Portable instructions for agents working in a project. |
| [`README.md`](README.md) | Public explanation, diagrams, and version history. |
| [`README-GOVERNANCE.md`](README-GOVERNANCE.md) | Maintainer and agent rules for updating this README and version log. |

## Core Idea

```mermaid
flowchart LR
  idea[User idea]
  gate{Clear enough?}
  req[Requirements stories]
  arch[Architecture decisions]
  ui[Interface design rules]
  code[Implementation]
  trace[Traceable history]

  idea --> gate
  gate -- clear --> code
  gate -- product behavior --> req
  gate -- structure or stack impact --> arch
  gate -- UI impact --> ui
  req --> code
  arch --> code
  ui --> code
  code --> trace
```

The file is intentionally small enough to be read often, but explicit enough to steer agent behavior.

## How An Agent Should Use `AGENTS.md`

```mermaid
flowchart TD
  start[Receive task]
  triggers[Check trigger matrix]
  docs[Read only relevant governance docs]
  validate{Need validation?}
  ask[Ask one A/B/C/D question]
  update[Update affected docs]
  implement[Implement or edit]
  summarize[Summarize result]

  start --> triggers --> docs --> validate
  validate -- yes --> ask --> update --> validate
  validate -- no --> implement --> update --> summarize
```

The important rule is not "document everything." The important rule is "document only the parts that make future work safer and cheaper."

## Versioning

This repository uses `MAJOR.MINOR` versions for the governance contract.

- Increment `MINOR` for compatible improvements, clarifications, compactness changes, and new maintenance guidance.
- Increment `MAJOR` for changes that redefine the governance model, remove major sections, or change the way agents are expected to work.
- Keep only the latest 20 version entries in this README.
- Before pushing to `master`, an agent should read [`README-GOVERNANCE.md`](README-GOVERNANCE.md), update the version, date, and changelog entry, then commit.

Current version: **1.0**

## Version History

| Version | Date | Summary |
| --- | --- | --- |
| 1.0 | 2026-05-21 | Initial public README, visual explanation, README governance rules, and compact `AGENTS.md` governance contract. |

## Intended Audience

This repo is for maintainers, builders, and agent users who want a lightweight governance layer they can copy into projects that need better agent discipline without a heavy process framework.
