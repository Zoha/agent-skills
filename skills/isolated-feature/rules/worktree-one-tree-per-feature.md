---
title: One Feature per Worktree and Branch
impact: CRITICAL
impactDescription: every merge carries exactly one reviewable change, instead of two features welded together
tags: git, worktree, branching, scope
---

## One Feature per Worktree and Branch

**Impact: CRITICAL (every merge carries exactly one reviewable change, instead of two features welded together)**

A worktree, its branch and the feature are the same unit. Name the tree after the feature so
`git worktree list` reads as the list of work in flight, and keep unrelated work out of it. A
follow-up to the same feature stays in the tree; a different feature gets a different tree.

**Incorrect (a second feature rides along "while I'm here"):**

```bash
# on feat/add-export, in ../app-add-export
# the export is working, so fix the unrelated date bug too
git commit -am "fix date formatting and add export"
git commit -am "more export polish"
# one branch now contains two features; neither can be reviewed or reverted alone
```

```bash
# and the tree no one can name
git worktree add ../app-temp -b stuff
git worktree add ../app-temp/app-again -b more-stuff   # a tree inside a tree
```

Why it is wrong: the merge becomes a bundle, the review comment "this date fix is fine but the export
is not" has nowhere to go, and reverting one change takes the other with it. A nested tree multiplies
the confusion — `git worktree remove` on the outer one does not know what to do with the inner.

**Correct (one feature, one branch, one tree, named for the feature):**

```bash
git worktree add ../app-add-export -b feat/add-export
git worktree add ../app-fix-date   -b fix/date-format   # separate feature, separate tree

git worktree list
# ../app                <sha> [main]
# ../app-add-export     <sha> [feat/add-export]
# ../app-fix-date       <sha> [fix/date-format]
```

Why it is right: each branch is one reviewable change, each tree is one working surface, and the list of
trees answers "what is in flight?" without reading any diffs.

Rules of thumb:

- **Follow the repo's branch convention.** If it uses `feat/`, `fix/`, `chore/` prefixes, match them; if
  it does not, use a plain descriptive name. Check `git branch -a` before inventing one.
- **A follow-up to the same feature is the same feature.** Review feedback, a missed edge case, a
  failing check on this branch: stay in the tree and keep committing.
- **An unrelated discovery gets its own tree** — or waits until the current feature is merged. It never
  gets committed on this branch.
- **Never nest a worktree inside another worktree.** Put trees as siblings of the main checkout.
- **Remove finished trees promptly** (see the cleanup rules). A stale tree in the list hides the real
  work in flight.

Reference: [git worktree](https://git-scm.com/docs/git-worktree)
