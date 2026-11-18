---
title: Brainstorm Before Building, Plan Before Multi-Step Work
impact: CRITICAL
impactDescription: the feature is the one that was asked for, not the first one that came to mind
tags: workflow, brainstorming, planning, requirements
---

## Brainstorm Before Building, Plan Before Multi-Step Work

**Impact: CRITICAL (the feature is the one that was asked for, not the first one that came to mind)**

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
