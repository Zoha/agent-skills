---
title: Never Edit the Shared Checkout
impact: CRITICAL
impactDescription: keeps one place where in-flight work lives, so no unrelated task inherits it
tags: git, worktree, isolation, dirty-tree
---

## Never Edit the Shared Checkout

**Impact: CRITICAL (keeps one place where in-flight work lives, so no unrelated task inherits it)**

Once the worktree exists, every mutation belongs to it: edits, generated files, dependency installs,
build output, test runs that write fixtures, and commits. In the shared checkout you may **read** and
you may run read-only git commands. You do not edit, and you do not switch its branch to get something
done.

**Incorrect (the shared checkout becomes a second work surface):**

```bash
# inside the shared checkout, on main
git stash                       # park whatever was there
git switch -c feat/add-export   # do some of the work here
# ... edit, test ...
git switch main
git stash pop                   # put it back and try to remember what happened
```

```bash
# and the quieter version: run the edit or the fix in the shared checkout
cd ../app
# ... one small fix, "it's only one file" ...
```

Why it is wrong: the stash ferry moves work into the one checkout every other task shares, and a
single-file fix in the shared checkout is the same violation with better manners — the next task to
open that checkout inherits it, and `git status` no longer means anything.

**Correct (mutate only in the worktree; inspect the shared checkout read-only):**

```bash
cd ../app-add-export            # all work happens here
# ... edit, build, test, commit ...

git -C ../app status            # read-only: how does the shared checkout look?
git -C ../app branch --show-current
```

Why it is right: there is exactly one place with in-flight changes, it has a branch name, and the
shared checkout stays a clean, predictable base for everyone else.

Rules of thumb:

- **`git status` in the shared checkout stays clean.** A change there is a bug, not a convenience.
- **No stash ferrying.** If work needs to move, it moves by committing on the feature branch.
- **Rebase and merge inside the worktree.** Switching the shared checkout's branch to "merge quickly"
  is the same mistake wearing a different hat.
- **Do not symlink `node_modules`, build caches or env files between the two trees.** Sharing them makes
  the isolation cosmetic and produces failures that only reproduce in one place.
- **If something genuinely must change outside the worktree** — a global tool config, a second
  repository — stop and say so. That is a decision for the user, not a silent exception.

Reference: [git worktree](https://git-scm.com/docs/git-worktree)
