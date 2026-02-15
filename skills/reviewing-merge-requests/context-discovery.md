# Context Discovery

Derive all review context from the current worktree. No URLs or IDs should be passed manually.

## Variables

### BRANCH

The current branch name. This becomes the MR source branch for lookup.

```bash
BRANCH=$(git branch --show-current)
```

### REMOTE_URL

The git remote URL for origin.

```bash
REMOTE_URL=$(git remote get-url origin)
```

### PROJECT_PATH

The GitLab project path extracted from the remote URL.

```bash
# SSH format: git@gitlab.3redgroup.local:operations/secure.git
PROJECT_PATH=$(echo "$REMOTE_URL" | sed 's|.*:||; s|\.git$||')

# HTTPS format: https://gitlab.3redgroup.local/operations/secure.git
# PROJECT_PATH=$(echo "$REMOTE_URL" | sed 's|https\?://[^/]*/||; s|\.git$||')
```

**Example:** `git@gitlab.3redgroup.local:operations/secure.git` yields `operations/secure`.

### PROJECT_ID

The numeric GitLab project ID. Required for MR API calls via `python-gitlab`.

```bash
python-gitlab project list --membership true --per-page 100 2>/dev/null | grep -A5 "path-with-namespace: $PROJECT_PATH" | grep "^id:" | awk '{print $2}'
```

**Ambiguity handling:** If multiple projects share the same repo name (e.g., `ops/secure` and `dev/secure`), iterate results and match the full `path-with-namespace` field against `PROJECT_PATH`:

```bash
python-gitlab project list --membership true --per-page 100 --output json 2>/dev/null \
  | python -c "
import sys, json
projects = json.load(sys.stdin)
matches = [p for p in projects if p.get('path_with_namespace') == '$PROJECT_PATH']
if matches:
    print(matches[0]['id'])
else:
    print('NOT_FOUND', file=sys.stderr)
    sys.exit(1)
"
```

### MR_IID

The merge request internal ID for the current branch. This is the MR-scoped number (not the global ID).

```bash
python-gitlab project-merge-request list \
  --project-id "$PROJECT_ID" \
  --source-branch "$BRANCH" \
  --state opened 2>/dev/null \
  | grep "iid:" | head -1 | awk '{print $2}'
```

**If no MR is found:** Continue the review without MR commenting. Inform the user:

> "No open merge request found for branch `$BRANCH`. Review will proceed locally only — MR commenting is unavailable."

### TARGET

The target (base) branch for the diff.

**Preferred:** Extract from the MR metadata if an MR exists:

```bash
python-gitlab project-merge-request get \
  --project-id "$PROJECT_ID" \
  --iid "$MR_IID" 2>/dev/null \
  | grep "target-branch:" | awk '{print $2}'
```

**Fallback:** If no MR exists, detect the default branch:

```bash
if git rev-parse --verify origin/master &>/dev/null; then
  TARGET="origin/master"
elif git rev-parse --verify origin/main &>/dev/null; then
  TARGET="origin/main"
else
  echo "Could not determine target branch" >&2
  exit 1
fi
```

### DIFF

The actual diff content for review. Collect three views:

```bash
# Full patch diff (primary review input)
git diff "$TARGET"...HEAD

# Summary statistics
git diff --stat "$TARGET"...HEAD

# Changed file list
git diff --name-only "$TARGET"...HEAD
```

Use the three-dot (`...`) syntax to diff from the merge base, not from the tip of the target branch. This shows only what the branch introduced.

## Discovery Order

Run these in sequence since each step depends on the previous:

1. `BRANCH` — no dependencies
2. `REMOTE_URL` — no dependencies
3. `PROJECT_PATH` — depends on `REMOTE_URL`
4. `PROJECT_ID` — depends on `PROJECT_PATH`
5. `MR_IID` — depends on `PROJECT_ID` and `BRANCH`
6. `TARGET` — depends on `MR_IID` (or fallback)
7. `DIFF` — depends on `TARGET`

## Edge Cases

- **Detached HEAD:** `git branch --show-current` returns empty. Abort with a message asking the user to check out a branch.
- **No remote:** `git remote get-url origin` fails. Abort with a message.
- **Multiple remotes:** Always use `origin`. If the user needs a different remote, they should set it as origin or pass it explicitly.
- **Large diffs:** If `git diff` output exceeds context limits, fall back to `--stat` and `--name-only`, then review files individually.
