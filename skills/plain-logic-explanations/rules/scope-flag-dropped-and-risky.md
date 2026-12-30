---
title: Flag Dropped Ideas and Risks in One Line Each
impact: MEDIUM
impactDescription: the reader learns what is no longer happening without a second review round
tags: explanation, scope, risks, feedback
---

## Flag Dropped Ideas and Risks in One Line Each

**Impact: MEDIUM (the reader learns what is no longer happening without a second review round)**

If part of the original plan no longer fits what the code does, say so plainly and in one line per
item - the assumption that was wrong, and what replaces it. Do the same for the handful of risks or
constraints that affect execution. Do not bury corrections in the middle of a section, and do not
pad them with proofs.

**Incorrect (silently dropping or over-explaining):**

```text
(Option A: the original item simply disappears from the plan, leaving the reader
to notice on their own that point 2 was never addressed.)

(Option B: three paragraphs about direct-parts, Cache API namespace design, and why the
manifest path is dormant in production, before finally saying "so we drop item 2".)
```

Why it is wrong: option A lets the reader believe an item they asked for is still being done.
Option B makes them audit an implementation argument they never asked for just to hear "not needed".

**Correct (one line per item, assumption -> reality -> replacement):**

```text
Dropped from the original plan:
- "Route segments through a manifest": HLS files do not have a manifest of parts, so that
  item cannot apply to them. The worker-side link memory already gives the same benefit.
- Re-enabling the disabled direct-download path: out of scope for this fix.

Watch:
- Cached links expire after about an hour, so the worker must never remember a link long
  enough to outlive that.
```

Why it is right: the reader sees exactly what changed in the plan and why, can object to a
dropped item, and is not asked to read code-level reasoning to get there.

Rules of thumb:

- **Format**: the assumption, the plain fact that contradicts it, the replacement - one line.
- **Only include code facts that change a decision.** Everything else belongs in the technical
  follow-up.
- **Say "we re-checked and this part is still correct"** when the reader's original plan was
  mostly right, rather than staying silent.
