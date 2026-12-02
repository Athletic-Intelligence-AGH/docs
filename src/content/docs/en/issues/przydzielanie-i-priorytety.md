---
title: Assignment and priorities
description: How we assign issues and set priorities.
---

Every issue in progress has exactly one owner (Assignee). One person is responsible for taking it to the end, even if someone else helps.

## Triage

New issues land in the **Backlog** column on the board. Once a week (e.g. 15 minutes after the team meeting) the coordinator or tech lead does triage:

1. Is the issue understandable? If not, add the `needs-info` label and ask the reporter.
2. Is it a duplicate? Close it with a link to the original.
3. Type, area and priority are set.
4. If it is too big, we split it.

## Priorities

| Label      | Meaning                                               | Response time                               |
| ---------- | ----------------------------------------------------- | ------------------------------------------- |
| `prio: P0` | Production is down, data loss, the whole team blocked | Immediately, we interrupt current work      |
| `prio: P1` | Important for the current goal or deadline            | In the current sprint                       |
| `prio: P2` | Worth doing, blocks nothing                           | When there is room, usually the next sprint |
| `prio: P3` | Idea / nice to have                                   | Backlog, reviewed once a quarter            |

## Who takes an issue

- **Self-service:** a person with free capacity takes an issue from the top of the `Ready` list and assigns it to themselves. We do not touch issues assigned to someone else without talking first.
- **Assignment by the coordinator:** for issues requiring specific knowledge, or when work has to be divided before a deadline.
- **WIP limit:** one person has at most 2 issues in `In progress` at a time. Started and abandoned issues block others.
- **`good first issue`:** new people start with these, which have a clear scope and a named person to help.

## Estimates and planning

We estimate in simple sizes (S = up to half a day, M = 1–2 days, L = 3 days or more). An issue larger than L is split. An estimate is a planning tool, not a promise, so if something outgrows its size, we say so in the issue as it happens.

## Milestones and board

- **Milestone** = a sprint, a release or an important deadline. An issue belongs to one milestone.
- **Board** (GitHub Projects) has the fields: Status, Priority, Size, Assignee, Milestone. One board per team or product, with views: a Kanban board, a backlog table, and a "my sprint" view.
