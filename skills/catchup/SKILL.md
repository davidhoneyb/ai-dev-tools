---
name: catchup
description: Read all changed files in the current git branch to add them to context.
min_claude_code_version: "1.0.0"
version: "1.0.0"
---

# Catchup

Read all files changed in the current branch compared to main.

## Implementation

1. Get changed files:
```bash
git diff --name-only main...HEAD
```

2. Use the Read tool to read each file (in parallel when possible)

3. Skip binary files, lock files, and generated files (package-lock.json, *.png, etc.)

4. After reading, simply confirm: "Read X files from branch [branch-name] into context."