---
title: Task from A to Z
description: A sample task taken through the whole workflow.
---

A cheat sheet showing how a single task moves through the whole workflow. The details of each step are described on the other pages of the documentation.

## Nine steps

1. **Report:** anyone creates an issue from a template (type, context, acceptance criteria). Status: Backlog.
2. **Triage:** the coordinator fills in type, area, priority and size. If it is clear, status: Ready.
3. **Start:** the person taking the task assigns themselves, status: In progress, and creates the branch `feat/123-description`.
4. **Work:** small commits in the Conventional Commits format, regular rebase onto `main`, a draft PR opened early if feedback is needed.
5. **PR:** after green CI and a self-review of the diff, switch to "Ready for review", description with `Closes #123`, reviewers tagged. Status: In review.
6. **Review:** the reviewer responds within 1 business day, comments with prefixes, decision Approve or Request changes.
7. **Fixes:** the author responds to every comment, adds commits, asks for another look.
8. **Merge:** approval + green CI + up-to-date branch, squash and merge, branch deleted automatically.
9. **Closing:** the issue closes itself, status: Done. If the change is visible to the user, it goes into the changelog at the next release.

## Quick checklists

### Before you open a PR

- [ ] There is an issue and it is linked
- [ ] The branch has the right name format and is rebased onto `main`
- [ ] Lint, build and tests pass locally
- [ ] I reviewed my own diff like someone else's PR
- [ ] The description says what, why and how to verify

### Before you click Approve

- [ ] I understand what this PR does and why
- [ ] I checked correctness, security and tests
- [ ] All my blockers have been addressed
- [ ] I am ready to answer for this change after the merge

### Before you do a release

- [ ] CI on `main` is green
- [ ] Changelog reviewed, version consistent with SemVer
- [ ] We know how to roll back the release
- [ ] Interested people have been informed
