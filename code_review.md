---
description: "**CODE REVIEW SKILL** — Perform a code review by analyzing the git diff between two branches. USE FOR: reviewing changes before pushing, catching bugs, identifying issues in diffs. Arguments: UpstreamBranch (default: upstream/main), CurrentBranch (default: current branch with local changes)."
---

# Code Review Skill

## Arguments

- **UpstreamBranch**: The base branch to compare against. Default: `upstream/main`
- **CurrentBranch**: The branch (or working tree) to review. Default: current branch including local uncommitted changes.

## Procedure

1. Determine the values of `UpstreamBranch` and `CurrentBranch`. Apply defaults if not provided.
2. Run the git diff to obtain the full changeset:
   - If `CurrentBranch` is the current branch with local changes (default), run:
     ```
     git diff <UpstreamBranch>
     ```
   - Otherwise, run:
     ```
     git diff <UpstreamBranch>..<CurrentBranch>
     ```
3. If the diff is large, split it into chunks and process each chunk sequentially.
4. For each changed file, read surrounding context using `read_file` if the diff alone is insufficient to understand the change.
5. Analyze every change for: bugs, logic errors, race conditions, security issues, missing error handling, typos, style violations, and incorrect API usage.
6. For each issue found, produce a comment using the **exact template below**.

## Output Template

For every issue, output a comment in this format:

```
<number>. <Title of the comment> | <Severity>
<link to the file and line(s) in question>
<Body of the comment>
```

### Severity Levels

| Severity | When to use |
|----------|-------------|
| **minor** | Stylistic issues, typos, naming suggestions, minor improvements that don't affect correctness. |
| **medium** | Logic that is likely incorrect, missing edge-case handling, suboptimal patterns that could cause issues. |
| **high** | Bugs, security vulnerabilities, data loss risks, race conditions, crashes, or broken functionality. |

### Link Format

Always link to the specific file and line(s) using workspace-relative markdown links:

- Single line: `[path/to/file.go](path/to/file.go#L42)`
- Line range: `[path/to/file.go](path/to/file.go#L42-L50)`

### Example Output

```
1. Nil pointer dereference on optional field | high
[pkg/controller/core/workload_controller.go](pkg/controller/core/workload_controller.go#L125)
`req.Spec.PodSets` can be nil when the workload is first created, but this line dereferences it without a nil check. This will panic at runtime if the field is unset.

2. Unused variable shadows outer declaration | minor
[internal/scheduler/scheduler.go](internal/scheduler/scheduler.go#L88)
The variable `err` declared here shadows the outer `err` from line 72. Consider using `=` instead of `:=` to avoid confusion.

3. Missing context cancellation check in loop | medium
[internal/queue/manager.go](internal/queue/manager.go#L200-L210)
This loop processes items without checking `ctx.Done()`. If the context is cancelled, the loop will continue running unnecessarily. Add a `select` on `ctx.Done()` inside the loop body.
```

## Rules

- Do NOT report issues that exist only in the upstream branch (i.e., removed code). Only review **added or modified** lines.
- Be precise. Every comment must reference a specific file and line number.
- Do not invent issues. If the diff is clean, say so.
- Keep comment bodies concise — 1-3 sentences is ideal.
- Order comments by severity: high first, then medium, then minor.
- At the end, provide a short summary: total number of issues found by severity.
