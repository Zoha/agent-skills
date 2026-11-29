# Isolated Feature

**Version 1.0.0**
Isolated Feature
November 2026

> **Note:**
> This document is mainly for agents and LLMs to follow when maintaining,
> generating, or refactoring codebases. It is generated from the rule files
> in `rules/` — edit those, not this file.

---

## Abstract

Workflow guide for shipping one feature without disturbing the shared checkout. Every feature gets its own git worktree and branch, is shaped and built through the superpowers process skills (brainstorming, planning, TDD, systematic debugging, verification-before-completion), and is merged back into the base branch and cleaned up once the session genuinely has nothing left to do there. Covers creating the worktree before the first edit, keeping the shared checkout untouched, one feature per tree, choosing the workflow skills by moment, proving the work before merging, the merge itself, removing the worktree and branch afterwards, and the case where work remains and the tree must stay.

---

## Table of Contents

1. [Worktree Isolation](#1-worktree-isolation) — **CRITICAL**
   - 1.1 [Create the Worktree Before the First Change](#11-create-the-worktree-before-the-first-change)
   - 1.2 [Never Edit the Shared Checkout](#12-never-edit-the-shared-checkout)
   - 1.3 [One Feature per Worktree and Branch](#13-one-feature-per-worktree-and-branch)
2. [Superpowers Workflow](#2-superpowers-workflow) — **CRITICAL**
   - 2.1 [Brainstorm Before Building, Plan Before Multi-Step Work](#21-brainstorm-before-building-plan-before-multi-step-work)
   - 2.2 [Run the Feature Through the Superpowers Skills](#22-run-the-feature-through-the-superpowers-skills)
   - 2.3 [Prove the Work in the Worktree Before Merging](#23-prove-the-work-in-the-worktree-before-merging)
3. [Merge & Cleanup](#3-merge--cleanup) — **CRITICAL**
   - 3.1 [Keep the Tree While Anything Remains](#31-keep-the-tree-while-anything-remains)
   - 3.2 [Merge Back When the Session Has Nothing Left](#32-merge-back-when-the-session-has-nothing-left)
   - 3.3 [Remove the Worktree After the Merge](#33-remove-the-worktree-after-the-merge)

---

## 1. Worktree Isolation

**Section Impact: CRITICAL**

### 1.1 Create the Worktree Before the First Change

**Impact: CRITICAL** — the feature never touches the shared checkout, so no half-finished work can leak into it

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

---

### 1.2 Never Edit the Shared Checkout

**Impact: CRITICAL** — keeps one place where in-flight work lives, so no unrelated task inherits it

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

---

### 1.3 One Feature per Worktree and Branch

**Impact: CRITICAL** — every merge carries exactly one reviewable change, instead of two features welded together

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

---

## 2. Superpowers Workflow

**Section Impact: CRITICAL**

### 2.1 Brainstorm Before Building, Plan Before Multi-Step Work

**Impact: CRITICAL** — the feature is the one that was asked for, not the first one that came to mind

Inside the worktree, the first artifact is not code. Brainstorm the shape of the change with the user
— what it does, what it deliberately does not do, which existing pattern it follows — and only then
implement. When the change spans more than a file or two, or has steps whose order matters, write the
plan down before starting.

**Incorrect (the request is treated as a complete specification):**

```text
"Add pagination to the orders query"
-> add `limit` and `offset` arguments -> ship
```

```text
"Refactor the sync job"
-> start moving files -> discover on step four that the config shape has to change
-> half the work is on a design nobody agreed to
```

Why it is wrong: the first guesses at the requirement (offset or cursor? default page size? who calls
it?) and calls the guess a decision. The second commits to steps before knowing them, so every
discovery invalidates work already done.

**Correct (design first, then a written plan, then execution):**

```text
"Add pagination to the orders query"
-> brainstorming: cursor or offset? page size? does an existing paginated query set the pattern?
-> agree the answers -> one small change, one test
```

```text
"Refactor the sync job"
-> brainstorming: invariants to keep, call sites, migration order
-> writing-plans: 5 ordered steps, each with a verification
-> executing-plans: step 1, verify, step 2, verify, ...
```

Why it is right: the decisions are made before the code depends on them, and the plan's steps are small
enough that a wrong turn costs one step rather than the branch.

Rules of thumb:

- **Brainstorming is not a formality.** If the request leaves a question that changes the code, ask it
  before writing the code.
- **Write the plan where it survives** — a plan file in the repo or the session's plan facility, not in
  your head. The worktree may outlive the context window.
- **A one-line fix does not need a plan file**, but it still needs the design question answered: which
  behaviour is correct?
- **Re-plan when reality disagrees.** Discovering a hidden dependency is a signal to update the plan,
  not to silently widen the change.

Reference: [Superpowers](https://github.com/obra/superpowers)

---

### 2.2 Run the Feature Through the Superpowers Skills

**Impact: CRITICAL** — design, tests and verification happen by default instead of being skipped under time pressure

A feature inside the worktree is not "edit until it looks right". It runs through the superpowers
process skills, each at the moment that matches it:

| Moment | Skill |
|---|---|
| Shaping what to build | brainstorming |
| Turning a multi-step idea into steps | writing-plans |
| Executing that plan | executing-plans (native path) |
| Writing implementation code | test-driven-development |
| A bug, a failing test, unexpected behaviour | systematic-debugging |
| About to say "done" | verification-before-completion |
| Integrating the branch | finishing-a-development-branch |

**Incorrect (the workflow is replaced by momentum):**

```text
"Add CSV export" -> open the service file -> write the export -> write tests afterwards
-> it compiles -> report it as done
```

```text
"Fix the flaky test" -> retry it three times -> it passed once -> call it fixed
```

Why it is wrong: the design questions were never asked, the test was written to match the code instead
of the requirement, and "done" rests on one green run under a different condition. The isolated branch
then merges work that was never actually verified.

**Correct (the skill is chosen before the action, and named out loud):**

```text
"Add CSV export" -> brainstorming: what is exported, which columns, how large
-> writing-plans: parse, serialize, endpoint, tests
-> test-driven-development: failing test first, then the export
-> verification-before-completion: run the checks, read the output, then report
```

Why it is right: each phase produces the artifact the next one needs, the tests describe the
requirement rather than the implementation, and "done" is a claim backed by observed output.

Rules of thumb:

- **Check for a matching skill before the first action** — including before exploring the code, and
  before asking a clarifying question the skill would tell you how to ask.
- **Announce the skill you are using** ("Using brainstorming to shape the export") so the workflow is
  visible rather than implied.
- **If a skill genuinely does not fit, say which one and why.** A stated exception is reviewable; a
  silent skip is not.
- **The global model policy still applies.** Pick the model your workspace requires; the workflow skills
  decide the process, not the model.

Reference: [Superpowers](https://github.com/obra/superpowers)

---

### 2.3 Prove the Work in the Worktree Before Merging

**Impact: CRITICAL** — the merge lands verified code, so the base branch never inherits a broken build

"Done" is a claim about observed output, made inside the worktree, from the branch about to be merged.
Run the checks the repository actually uses — typecheck, lint, build — plus only the tests that cover this
feature: any new tests written for it and any existing tests it touches or updates. Do not run the full
test suite as the merge gate; a full suite is not required to prove this change. If you cannot show the
output, the feature is not finished, whatever the diff looks like.

**Incorrect (done is inferred from the code):**

```text
- the function looks right
- the tests passed earlier, before the last three edits
- `npm test` probably passes; CI will say
-> merge
```

```bash
# ran in the shared checkout, which does not have this branch's changes
cd ../app && npm test
```

Why it is wrong: the first merges on a guess the base branch then pays for. The second ran the wrong
tree — green there says nothing about the branch being merged.

**Correct (the repo's own checks, in the worktree, output read):**

```bash
cd ../app-add-export
npm run typecheck
npm run lint
npm run build
# tests: only those covering this feature, e.g.
npm test -- path/to/feature.test.ts
```

```text
# paste or quote the actual result, e.g.
# Tests: 42 passed, 42 total
# tsc --noEmit: no errors
```

Why it is right: the last thing verified is the thing being merged, and the report is evidence rather
than confidence.

Rules of thumb:

- **Use the commands CI uses.** Read the workflow file or `package.json` scripts; a private shortcut is
  not proof.
- **Run them after the final edit**, not before it. A check that predates the last change proves nothing.
- **Run them again after merging the base branch in** — the merge can break things the feature branch
  never saw.
- **A failure is not "flaky" until it passes twice.** Retry once to confirm, then treat it as a real
  failure and debug it.
- **Report skips explicitly.** If a check cannot run in this environment, say which one and why; do not
  let silence stand in for a pass.

Reference: [Superpowers](https://github.com/obra/superpowers)

---

## 3. Merge & Cleanup

**Section Impact: CRITICAL**

### 3.1 Keep the Tree While Anything Remains

**Impact: CRITICAL** — prevents "merge to tidy up", which ends the isolation before the work is actually done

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

---

### 3.2 Merge Back When the Session Has Nothing Left

**Impact: CRITICAL** — finished work reaches the base branch instead of sitting in a worktree nobody merges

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

---

### 3.3 Remove the Worktree After the Merge

**Impact: CRITICAL** — the workspace and `git worktree list` describe only work that is still in flight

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

---

## References

- https://git-scm.com/docs/git-worktree
- https://git-scm.com/docs/git-merge
- https://github.com/obra/superpowers

---

*Generated by build-agents.ts from `rules/` — edit the rules, not this file.*
