---
title: Merge Back When the Session Has Nothing Left
impact: CRITICAL
impactDescription: finished work reaches the base branch instead of sitting in a worktree nobody merges
tags: git, merge, worktree, session, finish
---

## Merge Back When the Session Has Nothing Left

**Impact: CRITICAL (finished work reaches the base branch instead of sitting in a worktree nobody merges)**

When the feature is complete, verified, and the session has nothing further for this branch, merge it
back. A worktree is a staging area, not a destination: work that stays there is work no one else has.

**Incorrect (the merge is improvised, or skipped):**

```bash
# from inside the worktree, with uncommitted changes
git checkout main
git merge feat/add-export          # refuses, or merges something else than what you tested

# ...and the quiet failure mode:
# feature finished, session ends, worktree left behind, nothing merged
```

Why it is wrong: the first merges a tree whose last edits were never committed (so the merge carries an
older commit than the one that passed the tests), or silently switches the shared checkout's branch. The
second leaves the whole feature stranded in a sibling directory.

**Correct (commit, update from base, merge, verify the result):**

```bash
# 1. in the worktree: everything is committed and the checks are green
cd ../app-add-export
git status                              # clean
npm run typecheck && npm run lint        # verified on this exact commit
# tests: only those covering this feature, e.g. npm test -- path/to/feature.test.ts

# 2. take the base branch's latest changes
git fetch origin
git merge origin/main                   # or rebase, per the repo's convention

# 3. re-run the checks after the merge
npm run typecheck && npm run lint
# tests: only those covering this feature

# 4. merge into the base branch
cd ../app
git switch main
git pull --ff-only
git merge --no-ff feat/add-export       # follow the repo's merge style
```

Why it is right: the commit that was verified is the commit that merges, the base branch is current
before the merge, and a post-merge check catches what the update changed.

Rules of thumb:

- **Match the repository's merge style.** If history is linear, rebase the feature branch and
  fast-forward; if merges are used, `--no-ff`. Read `git log --graph` before choosing.
- **One feature per merge.** If the branch carries something else, that is the previous rule failing —
  split it before merging, not after.
- **Conflicts are resolved in the worktree**, then the checks are re-run there. Resolving them on the
  base branch means the base branch is now the workspace.
- **Push only if the repo's workflow pushes.** When it does, push the base branch once the merge is
  verified, not before.
- **Do not merge an unverified branch to "unblock" someone.** Merging is the last step, after proof.

Reference: [git merge](https://git-scm.com/docs/git-merge)
