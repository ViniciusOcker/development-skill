---
name: git-workflow
description: Enforce immutable main, develop-based branching, isolated task branches, and post-validation merges into develop.
---

# Git Workflow

## Core Rules

1. **`main` is immutable.** Never edit, commit, rebase, merge into, force-push, or delete `main`. Integration from `develop` into `main` is reserved exclusively for the human maintainer.
2. **Ensure `develop` exists.** Before creating a task branch, check whether `develop` exists. If it does not exist, create it from the current base commit (`main`) before starting task work, and inform the user.
3. **Always use a dedicated task branch.** Never make changes directly on `develop` or `main`, and never reuse a branch belonging to another task. Create a new branch from `develop` using a clear prefix:
   - `feat/<short-description>`
   - `fix/<short-description>`
   - `refactor/<short-description>`
   - `test/<short-description>`
   - `docs/<short-description>`
   - `chore/<short-description>`
4. **Preserve working tree state.** Inspect `git status` before creating branches or committing. Do not overwrite or stage unrelated pre-existing changes.

## Integration Flow

1. Make all task changes and commits on the dedicated task branch.
2. Run validation according to `test-workflow`.
3. Update documentation according to `docs-workflow`.
4. Only after both validation and documentation updates succeed, merge the task branch into `develop` and clean up if allowed by the user.
5. Report the branch name, commits created, merge status into `develop`, and remind the user that merging/rebasing `develop` into `main` remains a manual step.