---
name: ship
description: Use when the user directs you to ship the current Git task with "ship it", "shipt it", "let's ship it", or "lets ship it", or requests commit, merge to main, push all origins, and close worktree.
---

# Ship

Treat a shipping command as authorization to push the task on `main` to all configured push destinations. A question, quotation, negation, or discussion of shipping is not authorization.

Load the bundled [Git skill](../git/SKILL.md) and follow its push rules, including any explicit destination exclusions.

- **Task worktree** - Follow the **Close worktree** procedure with remote delivery required. Verify every requested remote `main` matches the merged commit before removing the worktree and local task branch. If delivery is partial, retain the worktree and report which destinations succeeded or failed.
- **Already on main** - Run relevant checks and commit only pending task changes, preserving unrelated staged and unstaged work. If the task is already committed, skip the commit. Push `main` and verify every requested remote `main` matches the local commit. Skip worktree cleanup.

Report the commit, push verification, and any cleanup or blocker.
