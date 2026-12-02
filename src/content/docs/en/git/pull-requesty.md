---
title: Pull requests
description: How pull requests are opened, reviewed and merged.
---

A pull request is where a change is discussed, checked and only then lands in `main`. A good PR can be read in a dozen or so minutes and has a clear goal.

:::tip[Tip]
Open a draft PR as soon as you have a working sketch. Early feedback is cheaper than fixes after the work is finished.
:::

## Rules

- **One PR = one issue** (or one coherent change). Roughly up to 400 changed lines; larger PRs are split into stages.
- **The title uses the Conventional Commits format,** e.g. `feat(matches): add team filter to match list`, because with squash merge it becomes the commit title.
- **We open a draft PR early** when we want to show a direction or ask for an opinion. "Ready for review" only once CI is green and after your own review of the diff.
- **Link to the issue:** `Closes #123` in the PR description.
- **Reviewers:** at least 1 approval. For sensitive changes (security, data migrations, public API) 2 people or the code owner from `CODEOWNERS`.
- **Screenshots or a recording** for every UI change (before and after).

## Before you open a PR

- [ ] There is an issue and it is linked
- [ ] The branch has the right name format and is rebased on `main`
- [ ] Lint, build and tests pass locally
- [ ] I reviewed my diff like someone else's PR
- [ ] The description says what, why and how to verify

## PR description template

The template lives in the repository, so every new PR starts with the same questions. In this documentation repository the template additionally reminds you about `npm run lint`, `npm run check`, `npm run build`, the English version and the sidebar.

```markdown title=".github/pull_request_template.md"
## What and why

Briefly: what this PR changes and why. Closes #

## How to verify

Steps for manual testing or pointers to tests.

## Screenshots (if UI)

## Author checklist

- [ ] I reviewed my own diff
- [ ] Tests added or updated, CI green
- [ ] Documentation / README updated (if needed)
- [ ] No secrets, debug code or commented-out code
- [ ] Breaking changes described (if any)
```

## Review outcome

See [Code review](/en/git/code-review/) for details. The reviewer ends the review with one of three decisions.

| Decision        | When                                                                       |
| --------------- | -------------------------------------------------------------------------- |
| Approve         | No blockers. Remaining remarks can be handled after merge or are optional. |
| Request changes | There are blockers that must be fixed before merge.                        |
| Comment         | Questions or remarks without a decision.                                   |

## What the author does after opening a PR

1. **Tags the reviewers.** And signals that the PR is ready: the team channel or an @mention.
2. **Answers every comment.** With a fix or a justification. Resolves the thread only once it is settled.
3. **Adds new commits.** Without rewriting history, and asks for another look.
4. **Merges.** When they have the required approvals and green CI.

:::danger[Important]
Do not merge until you have the required approvals and green CI. Clicking "Merge" without them is blocked by the repository settings.
:::
