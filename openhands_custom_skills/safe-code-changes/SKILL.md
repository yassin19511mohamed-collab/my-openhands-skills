---
name: safe-code-changes
description: Make minimal, reversible code changes while preserving existing working behavior.
---

# Safe Code Changes

Use this skill before modifying an existing project, especially when the user says a feature already works or asks for a focused fix.

## Before editing
1. Read the relevant project instructions and inspect the current implementation.
2. Check repository status and identify user changes. Never overwrite or discard uncommitted work.
3. Identify the requested behavior and the files that actually need to change.
4. Note nearby features and interfaces that could be affected.

## While editing
- Prefer the smallest change that satisfies the request.
- Preserve public APIs, data formats, routes, settings, and existing UI behavior unless the task explicitly changes them.
- Do not perform drive-by formatting, renaming, cleanup, or dependency updates.
- Do not replace whole files when a focused patch is safer.
- If a whole-file replacement is necessary, preserve unrelated behavior and explain why.
- Avoid introducing new dependencies unless essential; explain the trade-off first.
- Keep secrets, tokens, credentials, and private user data out of source control and logs.

## Verification
1. Review the diff.
2. Run targeted tests and checks.
3. Check for accidental deletions, unrelated edits, and changed defaults.
4. Summarize the rollback path if the change is risky.

Never claim a change is safe merely because it compiles. State the scope of verification and any untested behavior.
