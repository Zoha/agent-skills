---
title: Run the Feature Through the Superpowers Skills
impact: CRITICAL
impactDescription: design, tests and verification happen by default instead of being skipped under time pressure
tags: workflow, superpowers, process, skills
---

## Run the Feature Through the Superpowers Skills

**Impact: CRITICAL (design, tests and verification happen by default instead of being skipped under time pressure)**

A feature inside the worktree is not "edit until it looks right". It runs through the superpowers
process skills, each at the moment that matches it:

| Moment | Skill |
|---|---|
| Shaping what to build | brainstorming |
| Turning a multi-step idea into steps | writing-plans |
| Executing that plan | executing-plans, or subagent-driven-development for independent tasks |
| Writing implementation code | test-driven-development |
| A bug, a failing test, unexpected behaviour | systematic-debugging |
| About to say "done" | verification-before-completion |
| Integrating the branch | finishing-a-development-branch |

**Incorrect (the workflow is replaced by momentum):**

```text
"Add CSV export" -> open the service file -> write the export -> write tests afterwards
-> it compiles -> report it as done
```

```text
"Fix the flaky test" -> retry it three times -> it passed once -> call it fixed
```

Why it is wrong: the design questions were never asked, the test was written to match the code instead
of the requirement, and "done" rests on one green run under a different condition. The isolated branch
then merges work that was never actually verified.

**Correct (the skill is chosen before the action, and named out loud):**

```text
"Add CSV export" -> brainstorming: what is exported, which columns, how large
-> writing-plans: parse, serialize, endpoint, tests
-> test-driven-development: failing test first, then the export
-> verification-before-completion: run the checks, read the output, then report
```

Why it is right: each phase produces the artifact the next one needs, the tests describe the
requirement rather than the implementation, and "done" is a claim backed by observed output.

Rules of thumb:

- **Check for a matching skill before the first action** — including before exploring the code, and
  before asking a clarifying question the skill would tell you how to ask.
- **Announce the skill you are using** ("Using brainstorming to shape the export") so the workflow is
  visible rather than implied.
- **If a skill genuinely does not fit, say which one and why.** A stated exception is reviewable; a
  silent skip is not.
- **The global model policy still applies.** Pick the model your workspace requires; the workflow skills
  decide the process, not the model.

Reference: [Superpowers](https://github.com/obra/superpowers)
