---
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before merging to verify work meets requirements
---

# Requesting Code Review

Run the `my-review-pipeline` skill to catch issues before they cascade.

**Core principle:** Review early, review often.

## When to Request Review

**Mandatory:**
- After each task in subagent-driven development (`task` profile)
- After completing a major feature (`precommit` profile)
- Before merge to main (`precommit` profile)

**Optional but valuable:**
- When stuck (fresh perspective)
- Before refactoring (baseline check)
- After fixing a complex bug

## How to Request

**Per task:** run `my-review-pipeline` with the `task` profile. Give it the task's
base and head SHAs and the task text from the plan as extra context:

```bash
BASE_SHA=$(git rev-parse HEAD~1)  # commit before the task
HEAD_SHA=$(git rev-parse HEAD)
```

**Whole branch or before merge:** run `my-review-pipeline` with the `precommit` profile.
It works out the scope from the merge base itself.

## Act on Feedback

- Fix Critical issues immediately
- Fix Important issues before proceeding
- Note Minor issues for later
- Push back if the reviewer is wrong (with reasoning)

## Red Flags

**Never:**
- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Argue with valid technical feedback

**If the reviewer is wrong:**
- Push back with technical reasoning
- Show code or checks that prove it works
- Request clarification
