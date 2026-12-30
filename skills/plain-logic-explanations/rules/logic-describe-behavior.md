---
title: Describe Behavior, Not Implementation
impact: CRITICAL
impactDescription: the reader understands the plan without knowing the codebase
tags: explanation, plain-language, implementation-details, jargon
---

## Describe Behavior, Not Implementation

**Impact: CRITICAL (the reader understands the plan without knowing the codebase)**

Hold back file paths, function or variable names, config keys, queries, and code snippets. Name each
part by the role it plays in the story: "the worker", "the backend", "the fast cache", "the database",
"the viewer's player". Numbers are allowed when they are behavior the reader must judge - timeouts,
retries, limits, lifetimes - not as internal identifiers.

**Incorrect (implementation names carry the explanation):**

```text
In direct-parts.ts, fetchWithRefresh calls resolvePartUrl(partId, true) on 401/403/404/410.
But HlsProviderService.getDownloadUrl(file, partId) ignores options.refresh, so the
refresh argument is a no-op for HLS and the Redis key hls-download-url:* is returned again.
```

Why it is wrong: the reader must already know the file layout, function signatures, and cache keys
to follow a sentence whose point is simple: "asking for a fresh link currently returns the same dead
link."

**Correct (the same point in behavior terms):**

```text
When a stored link dies, the system already tries to ask the backend for a fresh one.
But for HLS videos the backend ignores that request and hands back the same cached link.
So a dead link stays dead until its cache expires.

Instead: the "give me a fresh link" request will bypass and replace the cached link.
```

Why it is right: the reader can follow, repeat, and judge the change without opening any file. The
engineer who implements it can find the relevant code from the plain description.

Rules of thumb:

- **Use role names, not symbol names.** "the worker's saved-link memory", not "Cache API entry".
- **Only keep a technical word if it names something the reader chose** (e.g. "HLS", "Telegram",
  "Cloudflare") or if the reader used it first.
- **Explain the consequence, not the mechanism**: "so it never hands out a dead link", not
  "because it writes expiresAt".
- **Technical depth is opt-in.** If the reader asks a follow-up technical question, answer it
  directly and technically; do not preload it into the plain version.
