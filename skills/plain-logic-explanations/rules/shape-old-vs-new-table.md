---
title: Use an Old vs New Table When Many Cases Change
impact: HIGH
impactDescription: branching failure rules stay scannable instead of turning into a wall of prose
tags: explanation, table, comparison, failure-handling
---

## Use an Old vs New Table When Many Cases Change

**Impact: HIGH (branching failure rules stay scannable instead of turning into a wall of prose)**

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
