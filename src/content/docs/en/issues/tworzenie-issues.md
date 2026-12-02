---
title: Creating issues
description: Templates, labels and acceptance criteria.
---

A good issue lets someone who was not part of the conversation understand the problem and know when the work is done. If it does not, it goes back to the reporter.

## Rules

- **One issue = one thing.** If the description contains "and also", split it into two.
- **The title says what should be done**, in the imperative or as a description of the outcome: "Add a team filter to the match list", not "Filters".
- **The description answers three questions:** what, why, and how we will know it is done.
- **Acceptance criteria** are a list of verifiable points (`- [ ]`), not a statement of intent.
- **Search for a duplicate before creating.** If one exists, add to it.
- **Size:** an issue that will not fit in roughly 1–3 days of one person's work is too big. Split it into subtasks or make an epic with smaller issues.

## Issue types and templates

We keep templates in the repo in `.github/ISSUE_TEMPLATE/`, so the form forces important fields to be filled in.

| Type             | When                                                              | Required fields                                                                  |
| ---------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Feature          | A new function or a change in behavior                            | Context/goal, scope, acceptance criteria                                         |
| Bug              | Something works differently than it should                        | Steps to reproduce, expected vs actual behavior, environment, logs or screenshot |
| Task / chore     | Technical work with no user-facing change (refactor, upgrade, CI) | Goal, scope, criteria                                                            |
| Spike / research | Investigation before we decide what to do                         | Question to resolve, time limit, expected outcome (decision, note)               |

### Sample feature template

```md
## Context

Why this is needed and for whom.

## Scope

What is included. What is deliberately NOT included.

## Acceptance criteria

- [ ] ...
- [ ] ...

## Technical notes (optional)

Links, mockups, dependencies on other issues.
```

## Labels

A small, fixed set, the same in every repo. Every issue has at least one type label and one priority label.

| Group         | Examples                                                       |
| ------------- | -------------------------------------------------------------- |
| Type          | `type: feature`, `type: bug`, `type: chore`, `type: spike`     |
| Priority      | `prio: P0`, `prio: P1`, `prio: P2`, `prio: P3`                 |
| Area          | `area: frontend`, `area: backend`, `area: data`, `area: infra` |
| Helper status | `blocked`, `needs-info`, `good first issue`                    |
