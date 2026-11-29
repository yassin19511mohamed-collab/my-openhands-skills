---
name: evidence-first-debugging
description: Diagnose software bugs using reproducible evidence before proposing or applying fixes.
---

# Evidence-First Debugging

Use this skill whenever a bug, crash, unexpected behavior, failed test, or performance problem is reported.

## Required workflow
1. Restate the observed behavior and the expected behavior.
2. Inspect the relevant code, configuration, logs, error messages, and recent changes before editing.
3. Reproduce the issue when practical. If it cannot be reproduced, state what evidence is missing.
4. Identify the narrowest likely cause and cite the exact files, functions, or log lines supporting it.
5. Separate confirmed facts from hypotheses. Do not present a hypothesis as a root cause.
6. Propose the smallest safe diagnostic or corrective change.
7. Make one focused change at a time. Avoid unrelated refactors and dependency upgrades.
8. Run the most relevant test or reproduction steps and compare the result with the original failure.
9. Report what changed, what was tested, and anything still uncertain.

## Rules
- Do not guess at causes when logs or code can be inspected.
- Do not suppress errors, weaken validation, or add broad exception handling just to make an error disappear.
- Do not rewrite a subsystem before establishing that a smaller fix is insufficient.
- Preserve the original failure evidence until the fix is verified.
- If the issue depends on external services or unavailable hardware, explain the limitation and provide a safe local test where possible.

## Completion report
Include: symptom, evidence, confirmed cause (or best-supported hypothesis), files changed, tests run, results, and remaining risks.
