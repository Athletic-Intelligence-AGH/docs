---
title: Branches and commits
description: Branch naming and Conventional Commits.
---

We use **trunk-based development with short-lived branches**: one main branch, `main`, and every change is made on its own branch that lives for a few days at most. We add long-lived branches (`develop`, `staging`, etc.) only when the project really needs them (e.g. a separate environment that has to differ from production).

## Branch naming

Format: `<type>/<issue-number>-<short-description>`, lowercase, words joined with hyphens.

```text
feat/123-team-filter
fix/145-crash-on-empty-match
chore/150-upgrade-node-22
docs/160-workflow-description
refactor/171-extract-parser
```

## Commits: Conventional Commits

Format: `type(scope): short description in the imperative mood`. This keeps history readable, and the changelog and versioning can be generated automatically.

```text
feat(matches): add team filter to match list
fix(parser): handle empty event arrays
chore(deps): bump vite to 6.1
docs: describe PR review rules
```

| Type       | Use                                        |
| ---------- | ------------------------------------------ |
| `feat`     | New feature                                |
| `fix`      | Bug fix                                    |
| `refactor` | Structure change without changing behavior |
| `docs`     | Documentation only                         |
| `test`     | Tests                                      |
| `chore`    | Dependencies, configuration, housekeeping  |
| `ci`       | CI/CD pipeline                             |

Rules: the first line is about 72 characters at most, and the commit body explains _why_, not _what_ (the diff shows that). A backward-incompatible change has `!` after the type (`feat(api)!: ...`) and a description in the `BREAKING CHANGE:` footer.

## Everyday work

```sh title="Terminal"
git switch main && git pull               # always start from a fresh main
git switch -c feat/123-team-filter        # new branch from the issue
# ... work, small commits ...
git fetch origin && git rebase origin/main  # update the branch before the PR
git push -u origin feat/123-team-filter
```

### Rebase or merge with `main`?

On your own branch use `rebase` (linear history), but only as long as nobody else uses that branch. Once a PR is under review, we do not rewrite history: we add new commits, and if a rebase was necessary, we push with `--force-with-lease`, never `--force`.

## What we do not do

:::danger[Secrets in the repository]
We do not commit secrets (keys, `.env`, tokens). If it happens, treat the key as leaked and rotate it; just removing the commit is not enough.
:::

- We do not push to `main` and we do not force push on shared branches.
- We do not commit large binary files and data (we use Git LFS or external storage).
- We do not mix unrelated changes in one commit (e.g. a refactor and a new feature).
