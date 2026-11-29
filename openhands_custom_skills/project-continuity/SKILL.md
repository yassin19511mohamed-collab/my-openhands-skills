---
name: project-continuity
description: Understand and preserve project context, architecture, decisions, and existing work before making changes.
---

# Project Continuity

Use this skill at the start of work in an existing repository or when continuing a task from an earlier session.

## Start-of-task procedure
1. Read repository-level instructions such as AGENTS.md, README, CONTRIBUTING, and relevant docs.
2. Inspect the directory structure and identify the actual app entry points, build system, test commands, and runtime.
3. Inspect Git status, current branch, and recent commits when available.
4. Search for existing implementations before creating new ones.
5. Identify relevant architectural decisions, constraints, known issues, and unfinished work from project documentation.
6. Confirm which environment is active (local machine, container, Codespaces, emulator, etc.) rather than assuming.

## Project-specific context
- For BEYOND THE PITCH: respect the existing Godot version, scene structure, GDScript conventions, target Android performance, and current branch. Do not modify unrelated scenes or replace working gameplay systems.
- For SONO: preserve the React/TypeScript/Vite frontend and FastAPI backend boundaries, local-first goal, existing media/download workflow, and stable project backup. Do not assume a queue or download bug has the same cause as a previous issue without fresh evidence.
- For Harmony: preserve privacy boundaries between partners, especially private onboarding answers and sharing permissions. Never expose private answers indirectly through prompts, summaries, logs, or reports.

## Rules
- Do not assume old notes are still accurate; verify important details against the current repository.
- Do not invent files, scripts, branches, endpoints, or completed features.
- If documentation conflicts with implementation, report the discrepancy and use the current code as evidence.
- Update documentation only when the task changes behavior, setup, architecture, or important decisions.

## Before finishing
Record the meaningful change, verification performed, and any follow-up work needed so another session can continue without rediscovering the same facts.
