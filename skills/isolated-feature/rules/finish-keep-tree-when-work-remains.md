---
title: Keep the Tree While Anything Remains
impact: CRITICAL
impactDescription: prevents "merge to tidy up", which ends the isolation before the work is actually done
tags: git, worktree, merge, session, wip
---

## Keep the Tree While Anything Remains

**Impact: CRITICAL (prevents "merge to tidy up", which ends the isolation before the work is actually done)**

Merging and removing the worktree is the **end** of the feature, not a way to reduce work-in-progress.
Keep the tree until there is genuinely nothing left for this branch in this session: no open review
comments, no queued follow-ups, no failing check, no decision waiting on the user.

**Incorrect (the tree is closed to make the workspace feel finished):**

```text
- the export works
- review left three comments and one is a real bug
- merge now, fix the comments on main afterwards
```

Why it is wrong: the isolation is over at exactly the moment it is still needed. The fixes land
directly on the base branch — the thing the worktree existed to prevent — and the branch that was
reviewed is no longer the code that ships.

**Correct (the tree stays until the remaining work is named and empty):**

```text
Before merging, answer: what is still open on this branch?
  - review comments?          -> fix in the tree, re-run checks
  - a follow-up task?         -> do it in the tree, or move it to its own feature
  - a decision for the user?  -> ask, keep the tree, resume when answered
  - nothing?                  -> merge (see the merge rule)
```

Why it is right: "nothing remains" is a fact you can state, not a feeling, and the branch that gets
merged is the branch that was verified.

Rules of thumb:

- **Name what remains before you merge.** If you cannot list it and show it empty, keep the tree.
- **Unsure means keep.** Keeping a worktree for another day is nearly free; merging early is not.
- **A pause is not an end.** If the session stops mid-feature, leave the tree in place and record where
  it is (`git worktree list` plus the branch name) so the next session resumes in it.
- **More work on the same branch stays in the same tree.** Only a different feature needs a different
  one.

Reference: [git worktree](https://git-scm.com/docs/git-worktree)
