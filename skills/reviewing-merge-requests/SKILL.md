---
name: reviewing-merge-requests
description: Use when reviewing code on a GitLab merge request branch, presenting findings, posting MR comments, or fixing issues in a worktree
---

# Reviewing Merge Requests

Review code on a GitLab MR branch, present findings by severity, and let the user choose to comment on the MR, fix locally, or skip each finding.

**Core principle:** Derive everything from the worktree. No URLs, no IDs -- just cd into the worktree and invoke.

**Announce at start:** "I'm using the reviewing-merge-requests skill to review this branch."

## Context Discovery

Follow the exact commands in [`./context-discovery.md`](./context-discovery.md) to derive all review context from the worktree.

**Discovery sequence** (each step depends on the previous):

1. **BRANCH** — current branch name (`git branch --show-current`)
2. **REMOTE_URL** — origin remote URL
3. **PROJECT_PATH** — GitLab project path extracted from the remote URL
4. **PROJECT_ID** — numeric GitLab project ID via `python-gitlab`
5. **MR_IID** — merge request internal ID for this branch
6. **TARGET** — target branch (from MR metadata, or fallback to `origin/master` / `origin/main`)
7. **DIFF** — full patch diff, stat summary, and changed file list using three-dot syntax

**No MR found:** If no open merge request exists for the branch, inform the user and continue. The review still works — only MR commenting is disabled.

Write all discovered context to `.review_notes/context.md` (see Session Persistence for the format).

## Review Dispatch

After context discovery, dispatch two review agents **in parallel** using the Task tool. Wait for both to complete before proceeding to consolidation.

### Agent 1: Code Reviewer

- **subagent_type:** `code-reviewer`
- **Prompt template:** [`./review-agent-prompt.md`](./review-agent-prompt.md)
- Substitute `{BRANCH_NAME}`, `{TARGET_BRANCH}`, `{MR_DESCRIPTION}`, `{CHANGED_FILES_LIST}`, and `{DIFF_OUTPUT}` with the values from context discovery
- Reviews all changed files for bugs, security issues, architecture problems, and logic errors

### Agent 2: Python Reviewer

- **subagent_type:** `python-reviewer`
- **Prompt template:** [`./python-review-agent-prompt.md`](./python-review-agent-prompt.md)
- Substitute `{BRANCH_NAME}`, `{TARGET_BRANCH}`, `{PYTHON_FILES_WITH_CONTENTS}`, and `{PYTHON_DIFF}` with the values from context discovery
- Reviews Python files for language-specific quality: PEP 8, type hints, idioms, docstrings, anti-patterns
- **Skip entirely** if no `.py` files appear in the changed files list

### Dispatch flow

```
context discovery complete
        │
        ├──► Task: code-reviewer (all changed files)
        │
        └──► Task: python-reviewer (Python files only, skip if none)
        │
   wait for both
        │
        ▼
   consolidation
```

## Findings Consolidation

Once both agents return their findings, consolidate the results into a single ordered list.

### Step 1: Deduplicate

If both agents flag the same `file:line` for the same issue, keep the finding with more detail and discard the other. Different issues on the same line are kept as separate findings.

### Step 2: Group by severity

Organize all findings into exactly three severity levels (matching the agent prompt templates):

1. **Critical** — bugs, data loss, security vulnerabilities, broken functionality
2. **Important** — architecture problems, missing error handling, logic gaps, significant style violations
3. **Minor** — maintainability concerns, style preferences, documentation gaps

### Step 3: Number sequentially

Assign a single sequential number across all severity groups. Critical findings are numbered first, then Important, then Minor:

```
Critical:  1, 2, 3
Important: 4, 5
Minor:     6, 7, 8
```

### Step 4: Tag origin

Mark each finding with its source reviewer so the user knows which agent caught it:

- `[code]` — from the code reviewer
- `[python]` — from the Python reviewer

**Example finding:**

```
3. [python] `app/db.py:45` — Mutable default argument `def query(params=[])` will share state across calls.
```

### Step 5: Write consolidated files

Write the final ordered findings to two files in `.review_notes/`:

- **`findings.md`** — all findings, grouped by severity, sequentially numbered, tagged by origin (this is the permanent record)
- **`pending.md`** — identical content initially; items are removed as they are addressed during the review session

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
