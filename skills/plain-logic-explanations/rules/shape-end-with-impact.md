---
title: End With What Changes for the User
impact: HIGH
impactDescription: the reader closes with the payoff and the sequence, not a list of tasks
tags: explanation, outcome, ordering, summary
---

## End With What Changes for the User

**Impact: HIGH (the reader closes with the payoff and the sequence, not a list of tasks)**

Close the explanation with the net effect on the people using the system, then the order of work.
This is the part the reader remembers and uses to decide whether to proceed. Keep it to a few
bullets - no new information should appear here for the first time.

**Incorrect (ends on the task list):**

```text
So the order is: fix logs, add worker cache, change backend timeouts, rewrite the
getFile retry logic, tune warmup. Let me know if you want me to start.
```

Why it is wrong: the last thing the reader sees is work for the implementer, so they close with
effort in mind instead of the outcome. Nothing tells them what success will look like.

**Correct (net effect first, order second):**

```text
Net effect for the viewer:
- A piece already looked up or downloaded never stresses the backend again.
- When Telegram is slow, the viewer either still gets the piece or fails fast with a
  clean error instead of waiting 8 seconds while the backend storms in the background.

Order: logs first -> worker link memory with refresh -> backend timing and cache checks
-> new failure rules -> warmup tuning. The first two must ship together; otherwise the
worker can end up remembering dead links permanently.
```

Why it is right: the reader now knows what improves, and the single sequencing constraint that
would make the rollout harmful if ignored.

Rules of thumb:

- **Write the payoff in the viewer's terms** ("gets the segment", "fails fast"), not the system's.
- **Name ordering constraints as constraints**: "ship X and Y together" or "measure before Z".
- **One sentence per risk** that changes how the plan is executed.
- **Do not restate the plan.** If a closing bullet repeats a change already explained, cut it.
