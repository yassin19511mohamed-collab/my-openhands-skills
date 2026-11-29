---
name: ai-task-planning
description: Turn broad feature requests into small, testable implementation tasks with clear acceptance criteria.
---

# AI Task Planning

Use this skill when a request is broad, multi-step, ambiguous, or likely to affect several parts of a project.

## Planning workflow
1. Identify the user's actual goal and the user-visible outcome.
2. Inspect the current implementation before designing a replacement.
3. Split the work into small, ordered tasks with clear boundaries.
4. Identify dependencies, risks, affected files/modules, and data migrations.
5. Define acceptance criteria that can be tested.
6. Separate essential scope from optional improvements.
7. Ask one focused clarification only when a missing decision blocks safe progress.

## Execution rules
- Do not implement the entire roadmap in one uncontrolled change.
- Complete a small vertical slice first when possible.
- Avoid speculative features and unnecessary architecture.
- Do not silently change requirements.
- Keep the user informed about important trade-offs and decisions.
- For agent handoffs, provide a precise task, repository context, constraints, files to inspect, expected output, and verification requirements.

## Task format
- Goal
- Current behavior
- Desired behavior
- Scope / out of scope
- Files or modules to inspect
- Acceptance criteria
- Risks
- Tests
