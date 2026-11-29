---
name: test-before-finish
description: Verify changes with appropriate automated and manual checks before reporting completion.
---

# Test Before Finish

Use this skill for every code change and feature implementation.

## Test selection
1. Find the project's documented test, lint, type-check, build, and run commands.
2. Choose the narrowest test that covers the changed behavior.
3. Add or update regression tests for bug fixes when practical.
4. Run broader checks when the change crosses module boundaries or affects critical behavior.

## Testing rules
- Do not claim tests passed unless you actually ran them and observed the result.
- Distinguish tests that passed, failed, were skipped, or could not be run.
- Do not change or delete tests merely to make the suite pass.
- Do not weaken assertions or disable checks without explicit justification.
- For UI work, verify the relevant screen/state and check common viewport sizes where possible.
- For APIs, test success cases, validation failures, and relevant error paths.
- For game changes, test the affected scene and gameplay interaction, not just script parsing.
- For mobile performance changes, test on representative hardware when available; otherwise label performance conclusions as estimates.

## Completion report
List exact commands or test procedures, results, and environment. Mention untested cases and why they were not tested.
