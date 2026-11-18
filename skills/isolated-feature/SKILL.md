---
name: isolated-feature
description: Use when starting any feature, fix, or refactor in a git repository — before the first edit — so the change happens in its own git worktree, is built through the superpowers skills (brainstorm, plan, TDD, verify), and is merged back and cleaned up once the session has nothing left for it. Triggers on "build X", "add X", "fix X", opening a branch, a shared checkout that is already dirty, or a finished branch still sitting in a worktree.
license: MIT
metadata:
  author: Zoha
  version: "1.0.0"
---

# Isolated Feature

## Overview

Three rules, in order, for every change that touches a repository:

1. **Isolate.** Create a worktree on its own branch *before the first edit*, and do the whole feature
   there. The shared checkout stays clean on the base branch.
2. **Work the process.** Run the feature through the superpowers skills — brainstorm the design, plan
   multi-step work, write the failing test first, verify with the repo's own checks.
3. **Close out.** When the session has nothing left for the branch, merge it back and remove the
   worktree. Until then the tree stays.

The value is not the directory. It is that a reviewer, the next session, and the base branch can all
tell what is in flight, what is finished, and what has actually been proven.

## When to Use

- Starting any feature, fix, refactor, or docs change in a git repository.
- The shared checkout is dirty, or another task is already using it.
- A branch has been built but not merged, and the session is running out of work.
- You are about to edit a file and have not yet created a worktree.

**When NOT to use:**

- Read-only work — answering a question, reading code, reviewing a diff. No worktree, no edit.
- The directory is not a git repository. Work in place, and still use the superpowers skills.
- The change belongs to an existing feature branch that already has a worktree. Use that tree.

## Rule Categories by Priority

<!-- GENERATED:START:sections -->
| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Worktree Isolation | CRITICAL | `worktree-` |
| 2 | Superpowers Workflow | CRITICAL | `flow-` |
| 3 | Merge & Cleanup | CRITICAL | `finish-` |
<!-- GENERATED:END:sections -->

## Quick Reference

<!-- GENERATED:START:rules -->
### 1. Worktree Isolation (CRITICAL)

- `worktree-create-before-first-change` - Create the Worktree Before the First Change
- `worktree-never-edit-shared-checkout` - Never Edit the Shared Checkout
- `worktree-one-tree-per-feature` - One Feature per Worktree and Branch

### 2. Superpowers Workflow (CRITICAL)

- `flow-brainstorm-then-plan` - Brainstorm Before Building, Plan Before Multi-Step Work
- `flow-use-superpowers-skills` - Run the Feature Through the Superpowers Skills
- `flow-verify-before-finishing` - Prove the Work in the Worktree Before Merging

### 3. Merge & Cleanup (CRITICAL)

- `finish-keep-tree-when-work-remains` - Keep the Tree While Anything Remains
- `finish-merge-when-session-done` - Merge Back When the Session Has Nothing Left
- `finish-remove-worktree-after-merge` - Remove the Worktree After the Merge
<!-- GENERATED:END:rules -->

## Close-Out Checklist

Run this at the end of the session, before removing anything:

- [ ] Every change is committed on the feature branch, in the worktree.
- [ ] The repository's checks pass **in the worktree**, on the current commit.
- [ ] The base branch has been merged in, and the checks pass again.
- [ ] Nothing remains for this branch: no review comments, follow-ups, or open decisions.
- [ ] The branch is merged into the base branch, and the result is verified.
- [ ] The worktree is removed, the branch is deleted, and `git worktree list` is clean.
- [ ] The session's working directory is back in the main checkout.

## Common Mistakes

| Mistake | What it costs |
|---|---|
| Editing first, adding the worktree later | The shared checkout holds the work; recovery needs a stash and a reset |
| "The worktree can wait until I finish" | Nothing about the isolation is real by then |
| Merging to reduce work-in-progress | The remaining fixes land on the base branch |
| Removing the directory with `rm -rf` | git's worktree bookkeeping is stale, and the path is stuck |
| Leaving a merged tree in place | Finished and in-flight work look the same in `git worktree list` |

## References

- [git worktree](https://git-scm.com/docs/git-worktree)
- [git merge](https://git-scm.com/docs/git-merge)
- [Superpowers](https://github.com/obra/superpowers)
