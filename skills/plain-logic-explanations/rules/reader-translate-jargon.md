---
title: Translate Jargon Into What It Does
impact: HIGH
impactDescription: every term carries its meaning with it, so no prior vocabulary is required
tags: explanation, plain-language, terms, reader-orientation
---

## Translate Jargon Into What It Does

**Impact: HIGH (every term carries its meaning with it, so no prior vocabulary is required)**

When a technical word is unavoidable, attach its meaning in the same breath. Prefer a short phrase
about function over the term itself: "the fast cache" over "Redis", "the worker" over "edge
function", "the heavy recovery action" over "forwardMessage". If the reader introduced the term
(e.g. "HLS", "worker"), it is fair game to reuse it.

**Incorrect (terms assumed known):**

```text
The per-segment GraphQL resolve with an 8s AbortController races the 20s
withResolutionBudget, and the 429 from Telegram is rethrown as HttpException
so the worker maps it to a generic 502.
```

Why it is wrong: an outsider cannot tell who is timing out, what depends on what, or why 429 and
502 matter to them. They must decode five terms before reaching the point.

**Correct (plain role names, with the meaning attached):**

```text
The worker waits 8 seconds for the backend. The backend keeps trying for 20 seconds,
so it keeps working on a request the worker already gave up on.

When Telegram says "too many requests", the backend does not try another bot or reuse
the last working link - the worker just reports a generic server error.
```

Why it is right: every actor is named by its role, the numbers are behavior, and the consequence
(why the reader should care) is explicit.

Rules of thumb:

- **Prefer verbs to nouns.** "asks the backend for a link", not "performs a resolution".
- **Define on first use**: "the fast cache (Redis)" once, then "the fast cache" after.
- **Do not define by another jargon word** - "single-flight coalescing" is not a definition.
- **Avoid raw status codes** unless the reader works with them; say "rate-limited", "server error",
  "not found".
