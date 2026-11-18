# Sections

This file defines all sections, their ordering, impact levels, and descriptions.
The section ID (in parentheses) is the filename prefix used to group rules.

---

## 1. Worktree Isolation (worktree-)

**Impact:** CRITICAL
**Description:** The feature lives in its own worktree on its own branch. The shared checkout stays on the base branch and stays clean, so isolation is real from the first edit, not reconstructed at merge time.

## 2. Superpowers Workflow (flow-)

**Impact:** CRITICAL
**Description:** The feature is run through the superpowers process skills — design, plan, execute, test, verify — instead of ad-hoc editing. The workflow is what makes the isolated branch reviewable and the merge trustworthy.

## 3. Merge & Cleanup (finish-)

**Impact:** CRITICAL
**Description:** When the session has nothing left for the branch, the work is merged back and the worktree removed. Until then the tree stays, so isolation is never traded away to reduce work-in-progress.
