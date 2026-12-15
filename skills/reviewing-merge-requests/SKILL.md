---
name: reviewing-merge-requests
description: Use when reviewing code on a GitLab merge request branch, presenting findings, posting MR comments, or fixing issues in a worktree
---

# Reviewing Merge Requests

Review code on a GitLab MR branch, present findings by severity, and let the user say which findings to comment on, fix locally, or skip.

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

After context discovery, run the `my-review-pipeline` skill with the `mr` profile.
Use the discovered TARGET for the scope, and pass the MR description as extra context.
The pipeline runs one reviewer per lens (correctness, slop, SOLID, patterns) in parallel,
consolidates the results and double-checks Critical and Important findings.

## Findings Consolidation

The pipeline returns findings already merged and grouped by severity
(Critical, Important, Minor). Then:

### Number sequentially

Assign a single sequential number across all severity groups. Critical findings are numbered first, then Important, then Minor:

```
Critical:  1, 2, 3
Important: 4, 5
Minor:     6, 7, 8
```

### Tag origin

Tag each finding with the lens that raised it, e.g. `[correctness]`, `[slop]`, `[solid]`, `[patterns]`.

**Example finding:**

```
3. [correctness] `app/db.py:45`: mutable default argument `def query(params=[])` shares state across calls.
```

### Write consolidated files

Write the final ordered findings to two files in `.review_notes/`:

- **`findings.md`**: all findings, grouped by severity, sequentially numbered, tagged by lens (the permanent record)
- **`pending.md`**: identical content initially; items are removed as they are addressed during the review session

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

Consolidated review findings from the review pipeline. Written after review dispatch completes. Findings are severity-grouped and numbered:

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

## Presenting Findings

List all findings in chat, grouped by severity: Critical first, then Important, then Minor,
followed by the pipeline's Questions and Verification sections.

Do not prompt per finding. The user replies with what to do, using these actions:

- **Comment**: post as a discussion thread on the MR
- **Fix**: apply the fix locally in the worktree
- **Skip**: move on without taking action

### Batching

Users can respond with multiple actions in a single reply:

- `"fix 3, 4, 6 and comment 1, 2"`: mixed actions by finding number
- `"skip all minor"`: bulk action on an entire severity group
- `"comment all critical, fix all important"`: bulk actions across severity groups

Parse the response and execute each action in sequence. If a response is ambiguous, ask for clarification before proceeding.
After executing, update `history.md` and `pending.md`.

## Posting MR Comments

Use `python-gitlab` to post comments on the merge request.

### Inline comments

When a finding maps to a specific new line in the diff, attach the comment to that line:

```bash
python-gitlab project-merge-request-discussion create \
    --project-id {PROJECT_ID} \
    --mr-iid {MR_IID} \
    --body "{COMMENT_BODY}" \
    --position '{POSITION_JSON}'
```

The `--position` parameter pins the comment to the exact file and line in the diff.

### General comments

When a finding spans multiple files or is architectural in nature, post a general note instead:

```bash
python-gitlab project-merge-request-note create \
    --project-id {PROJECT_ID} \
    --mr-iid {MR_IID} \
    --body "{COMMENT_BODY}"
```

### Comment style

Write like a colleague, not a tool. Reference [`./mr-comment-template.md`](./mr-comment-template.md) for the full style guide.

**Good:** "This looks like it could hit a None reference if the config key is missing -- might want to add a fallback or guard here."

**Bad:** "FINDING: NoneType error possible at line 42. RECOMMENDATION: Add null check."

Keep comments conversational, specific, and actionable. Explain *why* something matters rather than just stating what to change.

## Fixing Locally

When the user chooses **fix** for a finding:

1. **Implement the fix** -- only touch files listed in the finding. If the fix requires changes beyond those files, report this to the user and ask before proceeding.

2. **Run validation** in this order:
   - `ruff check {file}` -- lint the changed file
   - `python -m py_compile {file}` -- verify syntax
   - `pytest --collect-only` -- check if tests exist; if they do, run `pytest`

3. **Show a brief diff summary** of what changed so the user can verify the fix.

4. **Stage the changes** but do **not** commit. The user decides when and how to commit.

5. **On validation failure:** report exactly what broke (lint error, syntax error, test failure) and ask the user how to proceed -- retry, revert, or continue anyway.

## Summary

After all findings have been addressed, display a summary of the session:

```
Review complete:
- Commented on MR: #1, #2
- Fixed locally: #3, #4, #6
- Skipped: #5
- Remaining (from previous sessions): #8, #10
```

Include counts for each action type. If there are no items in a category, omit that line. The "Remaining" line only appears when `pending.md` still contains unresolved findings carried over from prior sessions.

Append the same summary to `.review_notes/history.md` with a timestamp.

## File Scope

The pipeline reviews ALL changed files regardless of language or type (Python, YAML, shell scripts, JSON, etc.).

## When Not to Use

- **No open MR and you only want to post comments** -- there is no MR target for inline or general comments. The review itself still works, but commenting is not possible without an MR.
- **Reviewing someone else's branch** -- this skill operates on your current worktree only. It derives context from the local checkout; it cannot review a remote branch you have not checked out.
- **Security-focused review** -- this skill catches obvious security issues as part of general code review, but it is not a substitute for a dedicated security audit tool. Use a purpose-built security review tool for that.

## Red Flags

**Never:**

- Auto-commit fixes -- leave changes staged, the user decides when to commit
- Post MR comments without user approval for each one
- Modify files outside the finding's scope without asking
- Skip validation after fixing
- Fabricate findings -- if the code is clean, say so

**If python-gitlab fails:**

- Check `~/.python-gitlab.cfg` for a valid token
- Check network access to `https://gitlab.3redgroup.local`
- Continue with review and fix workflows if only commenting is broken -- do not abort the whole review

**If the pipeline returns no findings:**

- Report "No issues found" honestly -- do not invent problems
- Offer to re-run with a broader scope or a specific focus area
