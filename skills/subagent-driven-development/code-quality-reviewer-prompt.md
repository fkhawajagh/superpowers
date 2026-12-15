# Code Quality Reviewer Prompt Template

Use this when running the code quality review for one task.

**Purpose:** Verify the implementation is correct and well-built.

**Only run after spec compliance review passes.**

Run the `my-review-pipeline` skill with the `task` profile:

```
Profile: task
Base: [commit before task]
Head: [current commit]
Extra context: Task N text from [plan-file], plus the implementer's report
```

**Returns:** counts by severity, findings (Critical/Important/Minor) with file:line and fix,
questions, and verification status.
