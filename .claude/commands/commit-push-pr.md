---
description: Commit staged changes, push the current branch, and open a pull request
---

Commit all staged changes, push to the current branch, and open a pull request. Run these steps in order, and stop and report if any step fails.

1. Run `git status` to show what will be committed. If nothing is staged, or the current branch is `main`, stop and tell me. Do not stage anything yourself.
2. Run `git diff --staged` to review the changes.
3. Write a commit message in Conventional Commits format (`type(scope): description`, plus a body explaining what changed and why), based only on what was staged.
4. Run `git commit` with that message.
5. Run `git push origin <current-branch>`, using the current branch name from `git branch --show-current`.
6. Run `gh pr create --fill` to open a pull request using the commit message as the PR body.

When finished, reply with the pull request URL.
