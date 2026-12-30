---
title: Keep Implementation Out Unless Asked
impact: MEDIUM
impactDescription: the plain explanation stays plain, and depth is one request away
tags: explanation, scope, technical-depth, follow-up
---

## Keep Implementation Out Unless Asked

**Impact: MEDIUM (the plain explanation stays plain, and depth is one request away)**

A plain explanation does not become better by carrying an appendix of implementation notes. Leave
out file names, function names, constants, and code samples entirely; the reader will ask if they
want them. When the reader does ask a follow-up technical question, answer that question directly
at full technical depth - do not force the whole explanation back into plain mode for it.

**Incorrect (implementation smuggled in "for completeness"):**

```text
The worker will store the result in caches.open('tlfire-part-urls-v1') under
/__tlfire_part_url/v1/{subject}/{partId} with Cache-Control: max-age=3600, and
compute freshness as now - resolvedAt <= 40 * 60 * 1000 ...
```

Why it is wrong: the reader just said they do not want implementation details. The appendix
reintroduces the exact friction the plain version was meant to remove, and often makes them stop
reading before the actual logic change.

**Correct (plain body, explicit offer at the end):**

```text
The worker remembers each resolved link per video piece and reuses it while it is fresh.
Fresh means under about 40 minutes old - safely below Telegram's one-hour link lifetime.

If you want the implementation plan (files, cache keys, exact limits), say so and I will
spell it out.
```

Why it is right: the behavior is complete without the details, and the reader controls when depth
arrives.

Rules of thumb:

- **No code, paths, symbols, or schema in the plain answer.** If unsure whether something counts
  as implementation, leave it out.
- **Offer the technical version once at the end**, not as a question that blocks the answer.
- **When the reader follows up technically**, drop the plain-language rule for that answer only.
- **When the reader says "I don't understand your suggestions at all"**, assume the previous
  answer carried too much implementation and rewrite the whole plan as behavior changes - do not
  just shorten it.
