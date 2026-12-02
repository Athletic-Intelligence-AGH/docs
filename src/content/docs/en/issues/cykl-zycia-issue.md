---
title: Issue lifecycle
description: Issue statuses and transitions from creation to closing.
---

An issue's status shows where the work is, so we do not have to ask in meetings. The status changes automatically where possible (GitHub Projects can do this when a PR is opened and merged), and manually where not.

## Statuses

| Status      | Meaning                                                          | Who moves it                                  |
| ----------- | ---------------------------------------------------------------- | --------------------------------------------- |
| Backlog     | Reported, awaiting triage or priority                            | Reporter                                      |
| Ready       | After triage, understandable, ready to be picked up              | Coordinator / tech lead                       |
| In progress | Someone is working on it, has an assignee and (usually) a branch | Assignee                                      |
| In review   | An open PR ready for review                                      | Automatically when a PR (non-draft) is opened |
| Done        | PR merged, acceptance criteria met                               | Automatically on merge                        |

## Rules for working with issues

- **When you start work:** assign yourself, move to `In progress`, create a branch with the issue number (e.g. `feat/123-team-filter`).
- **Link the PR to the issue** with a keyword in the PR description: `Closes #123` (or `Fixes #123`). After the merge GitHub closes the issue itself.
- **If a PR only partially resolves the issue**, write `Refs #123` and the issue stays open.
- **Questions and decisions** are recorded in issue comments, not in chat. This way the next person sees the history.
- **Scope change along the way:** add to the issue what changed and why. If the scope grows significantly, split off a new issue.
- **Blockers:** if something blocks the work for more than half a day, add the `blocked` label, a comment with a description, and tag the person who can help.
- **No progress:** an issue in `In progress` with no activity for 5 business days is brought up at the next meeting. Either we unblock it or we free the assignee.
- **Closing without implementation:** acceptable (`won't fix`, duplicate, outdated), but always with a comment explaining why.

## Sub-issues and epics

We create a larger feature as an epic with a list of sub-issues (GitHub supports sub-issues, or you can use a checklist `- [ ] #124`). An epic closes when all its sub-issues are closed.
