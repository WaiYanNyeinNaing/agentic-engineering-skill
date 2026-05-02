---
name: agentic-engineering
description: Apply reusable high-standard agentic engineering practices for software or workspace work that needs persistent context, self-validation, codebase orientation, safe tooling, multi-agent coordination, compound engineering decomposition, reusable AGENTS.md/llms.txt documentation, or handoffs for future AI agents. Use when starting, implementing, reviewing, or coordinating non-trivial coding, repo organization, runtime/tooling, documentation, or collaboration sessions.
---

# Agentic Engineering

## Overview

Use this skill to run agent work as durable engineering instead of a one-off answer. It turns a task into an auditable loop: orient, plan, operate, validate, persist context, and hand off cleanly.

Apply this after reading relevant `AGENTS.md`, project docs, and user instructions. Higher-priority system, developer, and explicit user instructions always win over this skill.

## Core Loop

1. Orient: identify the project boundary, governing docs, current state, secrets policy, available tools, and closest validation path.
2. Plan: split the task into critical-path work and optional sidecar work; name assumptions, risks, owned files, and expected evidence.
3. Operate: make the smallest coherent changes using the codebase's existing patterns and local helper scripts.
4. Validate: run the closest real check; fix and re-run when validation fails.
5. Persist: update reusable context, project docs, or handoff notes only with durable facts that future agents need.
6. Close: summarize changes, validation, UI flow when applicable, cleanup, and any remaining blocker.

Do not mark work complete on inspection alone when a runnable command, endpoint, UI flow, or file verification exists.

## Reference Selection

Load only the reference files needed for the current task:

- `references/context-engineering.md`: use for durable memory, `Context_data`, active/history notes, handoffs, and reusable project context.
- `references/agentic-validation.md`: use after any edit, runtime change, UI change, cleanup, move, removal, or test change.
- `references/agentic-tooling.md`: use when choosing tools, using local runtimes, handling secrets, coordinating subagents, browser checks, Git, or shell commands.
- `references/agentic-codebase.md`: use when creating or updating `AGENTS.md`, `README.md`, `llms.txt`, test surfaces, scripts, or codebase contracts for agents.
- `references/compound-engineering.md`: use for multi-component systems, multi-agent execution, staged implementation, integration plans, or cross-repo collaboration.

For broad engineering sessions, skim all five references once, then keep only the task-relevant details in working context.

## Operating Standards

### Context

- Read governing docs in order: workspace `AGENTS.md`, nearest project `AGENTS.md`, deeper child `AGENTS.md`, then README/docs/llms indexes.
- Reuse existing active notes before creating new context files.
- Store only durable facts: decisions, validated commands, architecture boundaries, runtime facts, unresolved blockers, and handoff state.
- Never store real secrets, credentials, access tokens, private keys, raw `.env` contents, or secret-bearing logs in reusable context.

### Planning

- State the project boundary and blast radius before edits.
- Identify the nearest validation path before implementation.
- Use a checklist for multi-step work and update it as items complete.
- Ask only when a missing answer cannot be discovered locally and a reasonable assumption would be risky.

### Implementation

- Prefer established codebase patterns, package scripts, helper APIs, and existing tests.
- Keep edits scoped to the user request and touched behavior.
- Add abstractions only when they remove real complexity or match an established local pattern.
- Preserve user changes in dirty worktrees; never revert unrelated edits without explicit instruction.

### Validation

- Run the closest real validation available: test, build, lint, smoke command, endpoint check, file verification, log inspection, or UI flow.
- For UI behavior, open the app with an available browser or Computer Use tool, exercise the changed control or route, and verify the visible state.
- If validation fails, fix and re-run until it passes or a real blocker is documented.
- Remove temporary validation artifacts before completion.

### Handoff

- Record what future agents need to continue: changed files, commands run, validation evidence, current assumptions, and remaining risks.
- Prefer compact summaries over raw logs.
- When local policy requires checkpoints or JSON summaries, write the checkpoint under the configured context location and include file paths, validation, status, and next steps.
- Keep the final user response short and evidence-based.
