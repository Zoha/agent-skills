# Plain Logic Explanations

**Version 1.0.0**
Plain Logic Explanations
December 2026

> **Note:**
> This document is mainly for agents and LLMs to follow when maintaining,
> generating, or refactoring codebases. It is generated from the rule files
> in `rules/` — edit those, not this file.

---

## Abstract

How to explain a technical plan, code change, bug, or proposal in plain language: lead with what the system does today and what it does instead, describe behavior rather than implementation, keep the reader oriented with the problem and the user-visible outcome, tabulate branching old-vs-new behavior, flag dropped ideas and risks in one line each, and hold back file names, symbols, and code unless the reader asks for them. Covers before/after framing for every change item, translating jargon into what things do, the shape of a good explanation, and the common mistakes that make an explanation feel technical even when it is short.

---

## Table of Contents

1. [Explain the Logic Change](#1-explain-the-logic-change) — **CRITICAL**
   - 1.1 [Show the Before and the After](#11-show-the-before-and-the-after)
   - 1.2 [Describe Behavior, Not Implementation](#12-describe-behavior-not-implementation)
2. [Orient the Reader](#2-orient-the-reader) — **HIGH**
   - 2.1 [Start With What Happens Today](#21-start-with-what-happens-today)
   - 2.2 [Translate Jargon Into What It Does](#22-translate-jargon-into-what-it-does)
3. [Shape the Explanation](#3-shape-the-explanation) — **HIGH**
   - 3.1 [End With What Changes for the User](#31-end-with-what-changes-for-the-user)
   - 3.2 [Use an Old vs New Table When Many Cases Change](#32-use-an-old-vs-new-table-when-many-cases-change)
4. [Respect the Boundary](#4-respect-the-boundary) — **MEDIUM**
   - 4.1 [Flag Dropped Ideas and Risks in One Line Each](#41-flag-dropped-ideas-and-risks-in-one-line-each)
   - 4.2 [Keep Implementation Out Unless Asked](#42-keep-implementation-out-unless-asked)

---

## 1. Explain the Logic Change

**Section Impact: CRITICAL**

### 1.1 Show the Before and the After

**Impact: CRITICAL** — every suggestion reads as a change in behavior, not a list of edits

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

---

### 1.2 Describe Behavior, Not Implementation

**Impact: CRITICAL** — the reader understands the plan without knowing the codebase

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

---

## 2. Orient the Reader

**Section Impact: HIGH**

### 2.1 Start With What Happens Today

**Impact: HIGH** — the change makes sense because the broken flow is already on the page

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

---

### 2.2 Translate Jargon Into What It Does

**Impact: HIGH** — every term carries its meaning with it, so no prior vocabulary is required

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

---

## 3. Shape the Explanation

**Section Impact: HIGH**

### 3.1 End With What Changes for the User

**Impact: HIGH** — the reader closes with the payoff and the sequence, not a list of tasks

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

---

### 3.2 Use an Old vs New Table When Many Cases Change

**Impact: HIGH** — branching failure rules stay scannable instead of turning into a wall of prose

When the change rewrites several cases (each failure type now does something different), a
three-column table - what happened, what the system did before, what it does instead - is clearer
than paragraphs. Keep cell text to a behavior, not a mechanism.

**Incorrect (nested prose for every branch):**

```text
Today, if Telegram is slow or returns a server error, the backend forwards the file to
another bot. Instead, it retries the same bot once; if that fails it uses the last working
link if recent, otherwise fails fast. But if Telegram says the file is unavailable to this
bot, the backend still forwards, though now at most two bots. And when rate-limited...
```

Why it is wrong: the reader loses track of which branch they are in after two sentences, and the
contrast between old and new disappears into the prose.

**Correct (one row per case, old next to new):**

```text
| What Telegram did          | Old behavior                        | New behavior                                  |
|----------------------------|-------------------------------------|-----------------------------------------------|
| Slow / server error        | Forward to other bots               | Retry same bot once, then use recent link     |
| Rate-limited               | Fail the whole request              | Cool down that bot, try one other, or reuse link |
| File unavailable to bot    | Forward to all bots                 | Forward to at most 2 bots                     |
| Unfixable error            | Forward anyway                      | Fail immediately                              |
```

Why it is right: each row is independently checkable, the change is visible across the middle
column, and the reader can question one branch without rereading the rest.

Rules of thumb:

- **Use the table for branches, prose for the reason behind them.** A sentence before the table
  is enough ("the old behavior reacts the same way to every failure").
- **Keep columns in a fixed order**: trigger, before, instead.
- **One trigger per row.** If a row needs "and" to trigger, split it.
- **Bold the behavior that changed** if the table is wide.

---

## 4. Respect the Boundary

**Section Impact: MEDIUM**

### 4.1 Flag Dropped Ideas and Risks in One Line Each

**Impact: MEDIUM** — the reader learns what is no longer happening without a second review round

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

---

### 4.2 Keep Implementation Out Unless Asked

**Impact: MEDIUM** — the plain explanation stays plain, and depth is one request away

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

---

## References

- https://diataxis.fr/explanation/
- https://www.plainlanguage.gov/guidelines/

---

*Generated by build-agents.ts from `rules/` — edit the rules, not this file.*
