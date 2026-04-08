---
name: diff-analysis
description: Analyze the difference between the current branch and upstream/main, then save a structured context file for coding agents. Use when you need to document branch changes, capture analysis for future agent sessions, or produce a handoff summary of what changed and why.
context: fork
tools: Bash, Read, Glob, Grep, Write
argument-hint: "[output-dir]"
arguments:
  OUTPUT_DIR: "Optional base directory for analysis files. Defaults to ./testbin. Branch subfolder and timestamped .md file are created inside."
---

# /diff-analysis — Branch Difference Analysis

Produces a thorough Markdown analysis of what changed on the current branch relative to `upstream/main` and saves it to a file.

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

The final directory for this branch's analysis files is:

```
BRANCH_DIR="${OUTPUT_BASE}/${BRANCH_WORD}"
```

Create the directory if it does not exist:

```bash
mkdir -p "${BRANCH_DIR}"
```

Generate the filename from the current timestamp:

```bash
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
OUTPUT_FILE="${BRANCH_DIR}/${TIMESTAMP}.md"
```

---

## Step 2 — Gather raw git data

Run the following commands and collect their output for use in the analysis:

```bash
# Commit log from upstream/main to current HEAD
git log upstream/main..HEAD --oneline --no-merges

# Full commit details (author, date, subject, body) for richer context
git log upstream/main..HEAD --format="%H %an %ad %s%n%b" --date=short --no-merges

# Stat summary of changed files
git diff --stat upstream/main...HEAD

# Full unified diff
git diff upstream/main...HEAD
```

If `upstream/main` does not exist, fall back to `origin/main`.

---

## Step 3 — Read changed files

From the diff stat, identify all changed files. For each changed file that is a source file (not generated, not vendor), read its current content using the Read tool. This gives you the post-change state needed to explain the new logic.

For Go files in particular, look at:
- New functions / methods added
- Modified function signatures
- Changed struct fields
- New interfaces
- Changed algorithm logic

---

## Step 4 — Produce the analysis

Write a Markdown document with the following structure. Be specific and concrete — this file will be consumed by coding agents in future sessions who have no other context about this branch.

```markdown
# Branch Analysis: <branch name>

**Generated:** <ISO timestamp>
**Base:** upstream/main
**Branch:** <branch name>

---

## Commit History

<git log output — one commit per line with hash, author, date, subject>

---

## Changed Files Summary

<git diff --stat output>

---

## High-Level Purpose

<2–4 sentence summary of what this branch is trying to accomplish overall, inferred from commit messages, PR description if available, and the nature of the diffs>

---

## Detailed Change Analysis

For each meaningfully changed file (group related files together):

### `<file path>`

**Original logic (upstream/main):**
<Describe what the code did before — inferred from the diff context lines and surrounding code>

**New logic (this branch):**
<Describe what the code does now — be specific about algorithms, data structures, control flow changes>

**Why this matters for agents:**
<Explain what an agent working on this codebase needs to know — gotchas, invariants, dependencies on other changed files>

---

## Cross-Cutting Concerns

<Patterns that span multiple files: new abstractions introduced, interfaces added or removed, packages restructured, configuration changes, API surface changes>

---

## Test Coverage

<List changed test files; describe what scenarios they now cover; note any gaps>

---

## Coding Agent Context

Key facts an agent must know to work effectively on this branch:

- <Bullet list of non-obvious facts: naming conventions introduced, invariants to preserve, files that must stay in sync, known TODOs left in the code>
- ...

```

---

## Step 5 — Save the file

Write the completed analysis to `$OUTPUT_FILE` using the Write tool.

Then confirm to the user:
```
Analysis saved to: <output_file path>
```

Show a brief summary (3–5 bullets) of the most important findings.
