---
name: plain-logic-explanations
description: Use when explaining a technical plan, code change, bug, review, or suggestion to the user - especially when they ask for less technical detail, say they do not understand the current explanation, ask what changes in the logic, or need to decide on a proposal without reading code. Explains behavior and before/after changes in plain language, keeping implementation details out unless requested.
license: MIT
metadata:
  author: Zoha
  version: "1.0.0"
---

# Plain Logic Explanations

How to explain a technical change so someone who does not remember the code can still follow it,
question it, and decide on it.

## Overview

The reader is not asking for a summary of the diff. They are asking: **what does the system do
today, what will it do instead, and why does that fix the problem?** Everything in this skill serves
that sentence.

Four moves, in order:

1. **Orient.** Open with the current flow as a few numbered plain steps, naming the failure at the
   step where it happens.
2. **State the change as before/after.** Every item is "now X, instead Y" in behavior terms -
   no file names, function names, config keys, or code.
3. **Map branching changes as a table.** When several failure cases each change behavior, show
   trigger / old / new in a table.
4. **Close with impact and order.** Net effect for the viewer, the shipping order, the one-line
   risks, and what was dropped from the original plan. Offer the technical version; do not include
   it.

The test of a good explanation: the reader can repeat the plan to a teammate in their own words,
and can point at which part they disagree with.

## When to Apply

Use this skill when:

- The user asks you to review or explain a plan, proposal, or set of fixes.
- The user says the explanation is too technical, too detailed, or that they do not remember the
  code / logic.
- The user needs to approve a change they will not implement themselves.
- You discovered the user's stated plan rests on a wrong assumption and need to explain the
  corrected plan.
- A written status or handoff needs to tell a non-implementer what changed.

**When NOT to use:**

- The user asks a direct implementation question ("which file is this in?", "what should the
  timeout be?"). Answer it technically.
- The user asks for code, a patch, or a technical design doc.
- You are writing for implementers who already share the technical context.

## Rule Categories by Priority

<!-- GENERATED:START:sections -->
| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Explain the Logic Change | CRITICAL | `logic-` |
| 2 | Orient the Reader | HIGH | `reader-` |
| 3 | Shape the Explanation | HIGH | `shape-` |
| 4 | Respect the Boundary | MEDIUM | `scope-` |
<!-- GENERATED:END:sections -->

## Quick Reference

<!-- GENERATED:START:rules -->
### 1. Explain the Logic Change (CRITICAL)

- `logic-before-and-after` - Show the Before and the After
- `logic-describe-behavior` - Describe Behavior, Not Implementation

### 2. Orient the Reader (HIGH)

- `reader-start-with-the-problem` - Start With What Happens Today
- `reader-translate-jargon` - Translate Jargon Into What It Does

### 3. Shape the Explanation (HIGH)

- `shape-end-with-impact` - End With What Changes for the User
- `shape-old-vs-new-table` - Use an Old vs New Table When Many Cases Change

### 4. Respect the Boundary (MEDIUM)

- `scope-flag-dropped-and-risky` - Flag Dropped Ideas and Risks in One Line Each
- `scope-offer-the-deep-dive` - Keep Implementation Out Unless Asked
<!-- GENERATED:END:rules -->

## Shape of a Good Explanation

```text
## What happens today
1. ...
2. ... <- the problem lives here

## What changes
- Now: ... / Instead: ...
- Now: ... / Instead: ...

| What happens          | Old behavior | New behavior |
|-----------------------|--------------|--------------|

## What we drop from the original plan
- <item>: <the assumption that no longer holds>; <what replaces it>

## Net effect for the viewer
- ...

Order: ... (name the one sequencing constraint)

If you want the implementation plan, say so.
```

## Common Mistakes

| Mistake | What it costs |
|---|---|
| Listing work items instead of before/after behavior | The reader sees chores, not a change in how the system works |
| Using symbol names ("the `resolvePartUrl` call", "the Redis key") | The reader has to decode the codebase to follow a simple point |
| Explaining the mechanism ("because it writes expiresAt") | The reader learns how, not what they will observe |
| Leaving the old flow implicit | The reader cannot judge the fix because they cannot see what broke |
| Dropping an original plan item silently | The reader assumes it is still being done |
| Pasting the technical version "for completeness" | Reintroduces the exact friction the plain version removed |
| Replying to "I don't understand" by shortening only | The problem is the implementation framing; rewrite as behavior |

## References

- [Diataxis: explanation documentation](https://diataxis.fr/explanation/)
- [Plain language guidelines](https://www.plainlanguage.gov/guidelines/)
