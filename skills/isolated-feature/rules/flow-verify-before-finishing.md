---
title: Prove the Work in the Worktree Before Merging
impact: CRITICAL
impactDescription: the merge lands verified code, so the base branch never inherits a broken build
tags: workflow, verification, tests, merge-gate
---

## Prove the Work in the Worktree Before Merging

**Impact: CRITICAL (the merge lands verified code, so the base branch never inherits a broken build)**

"Done" is a claim about observed output, made inside the worktree, from the branch about to be merged.
Run the checks the repository actually uses — test, typecheck, lint, build — and read the result. If you
cannot show the output, the feature is not finished, whatever the diff looks like.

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
npm test           # or pnpm test / cargo test / go test ./... — whatever the repo uses
npm run typecheck
npm run lint
npm run build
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
