---
name: code-review
description: Perform a thorough code review of the current branch relative to upstream/main. Reads the latest diff-analysis output for context, refreshing it if stale, then reviews every added/modified line for bugs, logic errors, race conditions, security issues, and style violations.
context: fork
tools: Bash, Read, Glob, Grep, Write, Skill
argument-hint: "[output-dir]"
arguments:
  OUTPUT_DIR: "Optional base directory where diff-analysis files are stored. Defaults to ./testbin. Must match the output-dir used when running diff-analysis."
---

# /code-review — Branch Code Review

Performs a structured code review of changes on the current branch relative to `upstream/main`, using the latest diff-analysis for context.

**Output directory:** `$OUTPUT_DIR`

---

## Step 1 — Resolve paths and names

```bash
BRANCH=$(git rev-parse --abbrev-ref HEAD)
```

Convert branch name to a single word (replace `/`, `-`, `.`, and any non-alphanumeric chars with empty string):

```bash
BRANCH_WORD=$(echo "$BRANCH" | tr -d '/-.' | tr -cd '[:alnum:]')
```

Determine the base output directory (`OUTPUT_BASE`):
- If `$OUTPUT_DIR` is non-empty, use it as the base output directory.
- Otherwise default to `./testbin`.

The directory for this branch's analysis files is:

```
BRANCH_DIR="${OUTPUT_BASE}/${BRANCH_WORD}"
```

---

## Step 2 — Find and validate the latest diff-analysis

Find the most recent analysis file in `$BRANCH_DIR`:

```bash
LATEST_ANALYSIS=$(ls -t "${BRANCH_DIR}"/*.md 2>/dev/null | head -1)
```

Check whether this analysis is up to date by comparing it against the most recent commit on the branch:

```bash
# Timestamp of last commit (epoch seconds)
LAST_COMMIT_TS=$(git log -1 --format="%ct" HEAD)

# Timestamp of the analysis file (epoch seconds)
ANALYSIS_TS=$(stat -c %Y "${LATEST_ANALYSIS}" 2>/dev/null || echo 0)
```

The analysis is **stale** (or missing) if any of the following are true:
- `$LATEST_ANALYSIS` is empty (no analysis file exists)
- `$ANALYSIS_TS` is less than `$LAST_COMMIT_TS` (the most recent commit happened after the analysis was written)

If the analysis is stale or missing, invoke the diff-analysis skill now, passing the same `$OUTPUT_BASE` as its output-dir argument:

```
/diff-analysis $OUTPUT_BASE
```

After diff-analysis completes, re-resolve `$LATEST_ANALYSIS`:

```bash
LATEST_ANALYSIS=$(ls -t "${BRANCH_DIR}"/*.md 2>/dev/null | head -1)
```

---

## Step 3 — Read the diff-analysis context

Read `$LATEST_ANALYSIS` using the Read tool. This provides:
- The full commit history of the branch
- A summary of changed files
- The high-level purpose of the branch
- Detailed per-file change analysis
- Cross-cutting concerns and coding agent context

Keep this context active throughout the review — it explains the *intent* behind changes, which is essential for judging correctness.

---

## Step 4 — Gather the raw diff

Run the following to obtain the full changeset:

```bash
git diff upstream/main...HEAD
```

If `upstream/main` does not exist, fall back to `origin/main`.

If the diff is large (> ~400 lines), split it into per-file chunks and process each file sequentially.

---

## Step 5 — Read file context where needed

For each changed file in the diff, if the diff alone is insufficient to understand the change (e.g., surrounding logic is needed to judge correctness), read the relevant sections using the Read tool.

For Go files in particular, pay attention to:
- Nil pointer dereferences on newly dereferenced fields
- Missing error handling on new function calls
- Race conditions in concurrent code (goroutines, shared state, missing locks)
- Incorrect API usage (wrong argument order, misused return values)
- Context cancellation not propagated or checked

---

## Step 6 — Perform the code review

Analyze every **added or modified** line for:

- **Bugs** — logic errors, off-by-one, nil dereferences, incorrect conditions
- **Security issues** — injection, unsafe input handling, exposed secrets, permission errors
- **Race conditions** — unsynchronized access to shared state, missing locks, goroutine leaks
- **Missing error handling** — unchecked errors, swallowed panics, missing context propagation
- **Incorrect API usage** — wrong function signatures, misused return values, deprecated APIs
- **Style violations** — naming, dead code, redundant checks, misleading comments
- **Typos** — in identifiers, string literals, comments, log messages

Do NOT report issues that exist only in the upstream branch (removed code). Only review **added or modified** lines.

---

## Step 7 — Resolve the output file path

Derive the review filename from the analysis filename:

```bash
ANALYSIS_BASENAME=$(basename "${LATEST_ANALYSIS}" .md)
REVIEW_FILE="${BRANCH_DIR}/${ANALYSIS_BASENAME}_code_review.md"
```

---

## Step 8 — Output the review

For every issue found, output a comment using this exact template:

```
<number>. <Title of the comment> | <Severity>
[<path/to/file>](<path/to/file>#L<line>)
<Body of the comment>
```

For a line range: `[path/to/file.go](path/to/file.go#L42-L50)`

### Severity Levels

| Severity | When to use |
|----------|-------------|
| **minor** | Stylistic issues, typos, naming suggestions, minor improvements that don't affect correctness. |
| **medium** | Logic that is likely incorrect, missing edge-case handling, suboptimal patterns that could cause issues. |
| **high** | Bugs, security vulnerabilities, data loss risks, race conditions, crashes, or broken functionality. |

### Rules

- Order comments by severity: **high** first, then **medium**, then **minor**.
- Be precise — every comment must reference a specific file and line number.
- Do not invent issues. If the diff is clean, say so.
- Keep comment bodies concise — 1–3 sentences is ideal.
- After all comments, provide a short summary: total number of issues found by severity.

### Example Output

```
1. Nil pointer dereference on optional field | high
[pkg/controller/core/workload_controller.go](pkg/controller/core/workload_controller.go#L125)
`req.Spec.PodSets` can be nil when the workload is first created, but this line dereferences it without a nil check. This will panic at runtime if the field is unset.

2. Missing context cancellation check in loop | medium
[internal/queue/manager.go](internal/queue/manager.go#L200-L210)
This loop processes items without checking `ctx.Done()`. If the context is cancelled, the loop will continue running unnecessarily. Add a `select` on `ctx.Done()` inside the loop body.

3. Unused variable shadows outer declaration | minor
[internal/scheduler/scheduler.go](internal/scheduler/scheduler.go#L88)
The variable `err` declared here shadows the outer `err` from line 72. Consider using `=` instead of `:=` to avoid confusion.

---
**Summary:** 1 high, 1 medium, 1 minor
```

If no issues are found, the body should be:

```
No issues found. The diff looks clean.
```

---

## Step 9 — Save the review

Write the complete review output to `$REVIEW_FILE` using the Write tool. The file should be a Markdown document with the same content as the review output above.

Then confirm to the user:
```
Code review saved to: <review_file path>
```
