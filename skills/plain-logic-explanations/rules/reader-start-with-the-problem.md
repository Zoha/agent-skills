---
title: Start With What Happens Today
impact: HIGH
impactDescription: the change makes sense because the broken flow is already on the page
tags: explanation, problem-statement, context, onboarding
---

## Start With What Happens Today

**Impact: HIGH (the change makes sense because the broken flow is already on the page)**

Before any proposal, walk through the current flow in plain numbered steps and point at the step
where it breaks. The reader may not remember the code or the architecture; the opening is how they
rebuild the mental model. Keep it to the handful of steps that the change touches.

**Incorrect (jumping straight to the fix):**

```text
We should add a worker-side URL cache and shorten the backend timeout to 6 seconds.
Also fix the refresh flag and add a per-bot cooldown.
```

Why it is wrong: the reader has no picture of the system, so "why a cache?", "why 6 seconds?" and
"what is being refreshed?" stay unanswered. They either ask basic questions or approve blindly.

**Correct (current flow, with the pain named at the step it happens):**

```text
What happens today:
1. The video is split into many small pieces. Each piece not yet stored in Cloudflare
   asks the backend for a working link.
2. If Telegram is slow to answer, the backend gives up after 4 seconds and immediately
   does the heavy recovery action: forwards the file to another bot.
3. Meanwhile the worker stops waiting at 8 seconds and returns an error to the viewer.
4. The viewer's player retries the piece -> another slow call -> another forwarding storm.
```

Why it is right: once the pain is visible at each step, every later change maps to a step the
reader already understands.

Rules of thumb:

- **Number the steps** so later sections can say "the step 2 problem".
- **Name the failure at the step where it occurs**, not in a separate "problems" dump.
- **Only describe the parts the plan touches.** A full architecture tour buries the problem.
- **State what is already being done right** if it matters (e.g. completed pieces are cached) so
  the reader knows the scope of the gap.
