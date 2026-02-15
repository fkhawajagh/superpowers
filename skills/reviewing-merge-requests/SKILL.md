---
name: reviewing-merge-requests
description: Use when reviewing code on a GitLab merge request branch, presenting findings, posting MR comments, or fixing issues in a worktree
---

# Reviewing Merge Requests

Review code on a GitLab MR branch, present findings by severity, and let the user choose to comment on the MR, fix locally, or skip each finding.

**Core principle:** Derive everything from the worktree. No URLs, no IDs -- just cd into the worktree and invoke.

**Announce at start:** "I'm using the reviewing-merge-requests skill to review this branch."

## Session Persistence

On first invocation, create a `.review_notes/` directory in the worktree root. This directory stores all review state so the skill can resume across sessions without re-running discovery or review agents.

### `.review_notes/context.md`

Review context metadata. Written once during context discovery.

```markdown
# Review Context

- **Branch:** feature/my-branch
- **Target:** main
- **Project ID:** 42
- **MR IID:** 117 (or "none" if no MR exists)
- **Project path:** group/subgroup/repo
- **Discovered:** 2026-02-15T14:30:00Z
```

### `.review_notes/findings.md`

Consolidated review findings from both agents (code-review and python-review). Written after review dispatch completes. Findings are severity-grouped and numbered:

```markdown
# Review Findings

## Critical
1. SQL injection in `app/db.py:45` — user input interpolated into query string

## Important
2. Missing authentication check on `/admin/reset` endpoint (`routes/admin.py:112`)
3. Broad exception handler swallows errors silently (`services/worker.py:78`)

## Minor
4. Unused import `os` in `utils/helpers.py:3`
5. Consider extracting duplicated validation logic in `models/user.py` and `models/account.py`
```

### `.review_notes/history.md`

Append-only log. Each entry records what happened during a session so the skill never loses track of prior decisions.

```markdown
# Review History

## 2026-02-15T14:35:00Z
- **Reviewed:** app/db.py, routes/admin.py, services/worker.py, utils/helpers.py, models/user.py, models/account.py
- **Commented on MR:** #1, #2
- **Fixed locally:** #3
- **Skipped:** #4, #5
```

### `.review_notes/pending.md`

Findings not yet addressed. Updated after each user action — remove items that were fixed or commented, carry forward skipped items.

```markdown
# Pending Findings

## Minor
4. Unused import `os` in `utils/helpers.py:3` *(skipped)*
5. Consider extracting duplicated validation logic in `models/user.py` and `models/account.py` *(skipped)*
```

### Session Resume Logic

```dot
digraph session_resume {
    rankdir=TB;
    node [shape=box, style=rounded];

    start [label="Skill invoked"];
    check [label=".review_notes/ exists?", shape=diamond];
    read [label="Read context.md,\nfindings.md,\npending.md,\nhistory.md"];
    present_pending [label="Present pending\nfindings to user"];
    discover [label="Run context\ndiscovery"];
    dispatch [label="Dispatch review\nagents"];
    write_files [label="Write all\n.review_notes/ files"];
    present_all [label="Present findings\nto user"];

    start -> check;
    check -> read [label="yes"];
    check -> discover [label="no"];
    read -> present_pending;
    discover -> dispatch;
    dispatch -> write_files;
    write_files -> present_all;
}
```

(Remaining sections added in subsequent tasks.)
