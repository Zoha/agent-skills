---
title: Show the Before and the After
impact: CRITICAL
impactDescription: every suggestion reads as a change in behavior, not a list of edits
tags: explanation, before-after, behavior, plan
---

## Show the Before and the After

**Impact: CRITICAL (every suggestion reads as a change in behavior, not a list of edits)**

Every change is described as a pair: what happens now, and what happens instead. The reader needs to
understand the old behavior before they can judge the new one. If a sentence describes an action
without saying which side of the change it belongs to, rewrite it.

**Incorrect (a list of work items):**

```text
1. Cache resolved URLs in the worker, keyed by subject+partId, TTL 45min
2. Remove the !route.partId bypass and route through manifest
3. Check Redis before Mongo in HlsProviderService
```

Why it is wrong: the reader sees chores, not a change in how the system behaves. They cannot tell
which problem each item solves, what the system did before, or what will be different after.

**Correct (every item is a before/after pair):**

```text
Today: every uncached segment request asks the backend for a working link.
Instead: the worker remembers the link for that segment and reuses it for a limited time.

Today: backend checks two database collections before its fast cache.
Instead: it checks the fast cache first and only loads the database on a miss.
```

Why it is right: the reader can picture both states and decide whether the "instead" is worth
doing, even without knowing any code.

Rules of thumb:

- **Start each change with "Now" and "Instead"**, or a table with those two columns.
- **State what the system does**, not what the engineer will edit.
- **If a change has no visible behavior change** (logging, retention), say so directly:
  "no runtime effect; this makes the next incident diagnosable."
