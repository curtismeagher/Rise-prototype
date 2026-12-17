# Git and Concurrent Development Workflow

## One writer per working copy
Only one AI or human should modify a given working tree at a time. Multiple assistants may work in parallel only when they have isolated branches/worktrees or separate clones and clearly separated file ownership.

## Before editing
- Check repository, branch, and working-tree status.
- Never overwrite or discard pre-existing uncommitted changes.
- Confirm the target branch and task scope.
- Create a task branch or checkpoint when appropriate.

## During work
- Commit coherent, reviewable units when authorized by the project's workflow.
- Avoid unrelated changes in the same commit.
- Do not force-push, rewrite shared history, delete branches, or discard user work without explicit approval.

## Handoff
Record branch name, latest commit, working-tree status, and any uncommitted changes in the handoff. The receiving developer must inspect these before editing.

## If Git is unavailable
Do not imply version-control protection exists. Explain the limitation and recommend a safe backup/checkpoint before significant changes.
