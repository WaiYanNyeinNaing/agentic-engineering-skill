# Agentic Tooling

## Tool Selection

Choose tools by evidence value and blast radius:

- Use `rg` and `rg --files` first for codebase discovery.
- Use structured parsers or existing project APIs for structured data.
- Use package scripts, Makefiles, test runners, and local helper scripts before inventing new commands.
- Use browser or Computer Use tools for UI behavior.
- Use official/current sources for unstable technical facts, libraries, laws, prices, schedules, or external product behavior.
- Use `apply_patch` for manual file edits when working in Codex.

## Shell Hygiene

- Run commands from the correct project boundary.
- Prefer focused commands that produce readable output.
- Avoid destructive commands unless the user clearly requested them and recovery is understood.
- Do not print secrets, `.env` contents, SSH credentials, private keys, or token-bearing logs.
- Clean temporary files created for validation.

## Secret Hygiene

- Keep real credentials in ignored local env files or existing machine-wide secret stores.
- Commit only templates such as `.env.example` with placeholders.
- Do not copy secrets into context notes, docs, screenshots, examples, prompts, or handoff files.
- If a secret-bearing file is open in the IDE, do not read it unless the task explicitly requires it.

## Subagents And Collaboration

Use subagents only when allowed by the current environment and governing instructions, and only when the work can be bounded.

Good subagent tasks:

- Independent codebase questions.
- Focused implementation in a disjoint file/module ownership area.
- Review or verification that can run in parallel with implementation.
- Long-running research or test jobs with clear outputs.

Avoid subagents for:

- Immediate blockers on the critical path.
- Vague ownership.
- Tasks requiring secrets.
- Work that would duplicate the primary agent's current task.

When delegating, provide:

- Goal and non-goals.
- Owned paths or modules.
- Read-only or write permissions.
- Relevant constraints from `AGENTS.md`.
- Required validation.
- Expected output format.

For JSON summaries, request this shape:

```json
{
  "status": "completed|blocked|failed",
  "changed_paths": [],
  "validation": [],
  "decisions": [],
  "blockers": [],
  "next_steps": []
}
```

Review returned changes before integrating them. Do not blindly trust a handoff.

## Local Runtime Overlays

Runtime defaults belong in workspace or project context, not inside this generic skill. When a local policy defines canonical runtimes, read it before choosing tools.

Examples of runtime overlays include local model aliases, search endpoints, tool server ports, credential file locations, or workspace-specific browser tools. Keep those details in the workspace policy, not in this public skill, unless they are intentionally portable.

Do not copy one workspace's local runtime values into another project unless they are explicitly intended there.

## Git Hygiene

- Check worktree state before committing or broad edits.
- Preserve unrelated user changes.
- Do not use `git reset --hard` or checkout/revert files unless explicitly requested.
- Commit only intentional scope.
- Verify tests before presenting a commit or PR as ready.

## Browser And UI Tools

Use browser tooling when the question is visual or interactive:

- Start the app if needed.
- Open the local URL.
- Exercise the workflow.
- Check layout, state, route, data, and console/network errors when relevant.
- Keep screenshots only when requested or useful as durable evidence.
