---
title: Remove the Worktree After the Merge
impact: CRITICAL
impactDescription: the workspace and `git worktree list` describe only work that is still in flight
tags: git, worktree, cleanup, branch, finish
---

## Remove the Worktree After the Merge

**Impact: CRITICAL (the workspace and `git worktree list` describe only work that is still in flight)**

A merged worktree has done its job. Remove it, prune its administrative entry, and delete the branch
once it is merged, so the next feature starts from a clean list of trees rather than a graveyard of
completed ones.

**Incorrect (the tree is deleted the wrong way, or not at all):**

```bash
rm -rf ../app-add-export        # the directory is gone; git still thinks the worktree exists
git worktree list               # ...and lists a path that no longer resolves
```

```text
# or: merged months ago, tree still there
../app-add-export   <sha> [feat/add-export]   # nobody remembers whether this is done
```

Why it is wrong: `rm -rf` bypasses worktree bookkeeping, so `git worktree list` lies and
`git worktree add` on the same path can refuse. Leaving the tree forever has the same effect more
slowly: an ambiguous list where finished and in-flight work look identical.

**Correct (leave the tree first, then remove, prune and delete the branch):**

```bash
cd ../app                          # never remove a tree the shell is inside
git worktree remove ../app-add-export
git worktree prune
git branch -d feat/add-export      # refuses if the branch is not merged — that refusal is the safety net
git worktree list                  # only the main checkout remains
```

Why it is right: git removes the directory and its bookkeeping together, `git branch -d` proves the
merge happened, and the remaining list is exactly the work still open.

Rules of thumb:

- **Remove right after the merge**, while the branch name and the intent are still obvious.
- **Let `git worktree remove` refuse.** It refuses when the tree has modified or untracked files; read
  them before reaching for `--force`. Force is for a tree whose work is confirmed merged or abandoned,
  not for a warning you did not read.
- **Use `-D` only with evidence.** If `git branch -d` refuses, the branch has commits the base branch
  does not. Find out why before deleting it.
- **Get the session out of the tree first.** If the harness's working directory is still inside it, move
  the session back to the main checkout before removing the directory.
- **Check the debris.** `git worktree list --porcelain` and `git status` in the main checkout should both
  look clean when you are done.

Reference: [git worktree](https://git-scm.com/docs/git-worktree)
