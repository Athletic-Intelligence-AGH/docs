---
title: GitHub configuration
description: Branch protection, CODEOWNERS and automations.
---

The rules in this document are easier to maintain when GitHub enforces them rather than people's memory. Below is the minimal configuration of every new repo (Settings in the repo or a ruleset at the organization level).

## Protecting the `main` branch (Rulesets / Branch protection)

- [ ] A Pull Request is required before merge (no direct push)
- [ ] At least 1 approval; approvals are dismissed after new commits
- [ ] Required status checks (lint, build, tests) and an up-to-date branch
- [ ] All comments must be resolved before merge
- [ ] Force push and deletion of `main` are blocked
- [ ] Only squash merge is allowed (the rest disabled in repo settings)
- [ ] Branches are deleted automatically after merge

## Files in the repository

| File                               | Purpose                                                                       |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| `README.md`                        | What it is, how to run it locally, how to run the tests                       |
| `CONTRIBUTING.md`                  | A summary of this document: branches, commits, PRs, link to the full workflow |
| `.github/ISSUE_TEMPLATE/`          | Templates: feature, bug, task, spike (+ `config.yml` with links)              |
| `.github/pull_request_template.md` | PR description template with the author checklist                             |
| `.github/CODEOWNERS`               | Who is automatically the reviewer for given paths                             |
| `.github/workflows/`               | CI (Actions)                                                                  |
| `.github/dependabot.yml`           | Automatic dependency updates                                                  |
| `.gitignore`, `.editorconfig`      | Repo hygiene, consistent file format                                          |

### CODEOWNERS example

```text title=".github/CODEOWNERS"
# by default the team is responsible for everything
*               @org/team-core
/frontend/      @org/team-frontend
/data-pipeline/ @org/team-data
/.github/       @org/maintainers
```

## Permissions

- Principle of least privilege: team members `Write`, maintainers `Maintain` or `Admin`, outside people `Read`.
- We grant access through **teams** (GitHub Teams), not individuals.
- We keep secrets in GitHub Secrets (repo or environment), never in code.

## Automations worth enabling

- Adding new issues and PRs to the board (GitHub Projects workflow).
- Moving the status when a PR is opened and after merge.
- Labeling PRs by changed paths (`actions/labeler`).
- Marking inactive issues (stale bot), with a cautious threshold so important things are not closed.
- Dependabot and secret scanning with notifications to maintainers.

## To be decided by the team

The points below depend on the team's needs and are best decided once, then written into the documentation:

- [ ] Do we need a separate branch for the test environment (`staging`), or is `main` + feature flags enough?
- [ ] How many approvals do we require by default (1 or 2) and for which paths 2?
- [ ] One tool for the board: GitHub Projects, Jira or Linear?
- [ ] Language of issues and PRs: Polish or English (especially when working with people outside Poland)?
- [ ] Sprint length (1 or 2 weeks) or continuous flow (Kanban)?
