---
title: Rule Title Here
impact: MEDIUM
impactDescription: Optional description of impact (e.g., "keeps the shared checkout clean")
tags: tag1, tag2
---

## Rule Title Here

**Impact: MEDIUM (optional impact description)**

Brief explanation of the rule and why it matters. Say what stage of the feature it governs
(create, work, verify, merge, clean up) and what goes wrong when it is skipped.

**Incorrect (description of what's wrong):**

```bash
# The shortcut or habit that breaks the rule
git switch main
```

Why it is wrong: the concrete consequence — stale work, a dirty shared checkout, an
unmergeable branch, a leaky merge.

**Correct (description of what's right):**

```bash
# The command sequence the rule asks for
git worktree add ../repo-feature -b feat/feature
```

Why it is right: the concrete benefit, stated in terms of what a reviewer or the next
session can now rely on.

Rules of thumb:

- One short, checkable statement.
- Another, with the observable signal to look for.

Reference: [Link to documentation or resource](https://example.com)
