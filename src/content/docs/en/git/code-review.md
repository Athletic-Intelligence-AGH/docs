---
title: Code review
description: Code review guidelines.
---

Review has two goals: catching problems before merge and spreading knowledge about the code across the team. The reviewer responds to a PR for the first time within **1 business day**. If they cannot, they say so openly and point to someone else.

## What the reviewer looks at (in this order)

1. **Goal and scope:** does the PR do what the issue says, and nothing more?
2. **Correctness:** logic, edge cases, error handling.
3. **Security and data:** secrets, input validation, permissions, migrations.
4. **Tests:** is the change reasonably covered, and do the tests check behavior, not implementation?
5. **Readability and maintenance:** names, structure, comments where the code does not speak for itself.
6. **Style:** the formatter and linter handle that, not a human.

## How we comment

- A comment is about the code, not the person. "This function does two things", not "You did this wrong".
- We mark the weight of a comment with a prefix:
  - `blocker:` must be fixed before merge,
  - `suggestion:` worth considering, the decision belongs to the author,
  - `nit:` a minor detail, can be ignored,
  - `question:` I want to understand, we do not necessarily change anything.
- We always give a reason and, where possible, a concrete proposal (GitHub has `suggestion` blocks).
- It is worth saying what is good, too. A review is not just a list of defects.

## Review outcome

| Decision        | When                                                                       |
| --------------- | -------------------------------------------------------------------------- |
| Approve         | No blockers. Remaining remarks can be handled after merge or are optional. |
| Request changes | There are blockers that must be fixed.                                     |
| Comment         | Questions or remarks without a decision.                                   |

## Disagreements

If there is no agreement after two rounds of comments, we move the conversation to a short call or chat and write the outcome down in the PR. If there is still no agreement, the maintainer or tech lead decides. The decision is about the code and is not a win for either side.

:::note[Review is work]
Reviewing someone else's PR is real work, not an extra after hours. We reserve time for it in planning.
:::

## Before you click Approve

- [ ] I understand what this PR does and why
- [ ] I checked correctness, security and tests
- [ ] All my blockers have been addressed
- [ ] I am ready to answer for this change after merge
