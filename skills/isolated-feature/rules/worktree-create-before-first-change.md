---
title: Create the Worktree Before the First Change
impact: CRITICAL
impactDescription: the feature never touches the shared checkout, so no half-finished work can leak into it
tags: git, worktree, isolation, branch, setup
---

## Create the Worktree Before the First Change

**Impact: CRITICAL (the feature never touches the shared checkout, so no half-finished work can leak into it)**

A feature begins with a worktree, not with an open editor. Create the worktree on its own branch
**before the first edit**, then read, edit, build, test and commit entirely inside it. The shared
checkout stays on the base branch, clean, for the whole feature.

**Incorrect (work starts in the shared checkout, the worktree is "added later"):**

```bash
# inside the shared checkout, on main
# ... edit five files, run the tests, fix two more ...
git worktree add ../app-add-export -b feat/add-export   # too late: the work is already here
```

Why it is wrong: the edits, the dirty working tree and every half-applied change are in the checkout
that every other task, agent and build also uses. Adding a worktree afterwards does not move them;
recovering means a `git stash` and a reset, which is manual and lossy.

**Correct (the worktree exists before the first edit, and every command runs in it):**

```bash
git worktree add ../app-add-export -b feat/add-export
cd ../app-add-export
npm ci                      # a worktree is a fresh checkout: install what the repo needs
git status                  # clean, on feat/add-export
```

Why it is right: the branch is created at the base commit, the shared checkout is untouched, and the
first edit already has a safe place to land.

**Use the harness's own worktree tool when it has one.** Some harnesses expose a worktree command that
creates the tree, names the branch and moves the session in one step. Prefer it; it does the same thing
as the commands above and keeps the session pointed at the right directory. Otherwise `git worktree add`
is the whole job.

Rules of thumb:

- **Branch from the branch you will merge into** (usually the default branch), so the merge base is
  correct from the start.
- **A worktree is not a clone.** Local env files, `.env.local`, and untracked tooling config are not
  copied; copy what the repo needs before the first build.
- **Point the session at the worktree.** If the harness tracks a working directory, move the session
  there rather than relying on later commands to `cd`.
- **Verify with `git worktree list`** before editing: the new tree should be listed with its branch.

Reference: [git worktree](https://git-scm.com/docs/git-worktree)
