# Agentic Codebase

## Purpose

An agentic codebase is easy for future agents and humans to re-enter. It exposes boundaries, commands, contracts, and validation paths directly in the repo instead of relying on memory.

## Documentation Set

Prefer this minimal set for reusable projects:

- `README.md`: human setup, purpose, architecture, run commands, API/usage, environment, tests, and scope boundaries.
- `AGENTS.md`: coding-agent rules, exact validation commands, project map, contracts, secret hygiene, and negative constraints.
- `llms.txt`: compact machine-readable path map and hard boundaries.

Keep these documents complementary. Do not make every file a full duplicate.

## AGENTS.md Shape

Put critical rules at the top:

- Secret and destructive-operation constraints.
- Exact build/test/lint/run commands.
- Project map with important paths.
- Architecture contracts and data boundaries.
- Validation requirements.
- Negative constraints: APIs, patterns, or directories not to use.
- Context note locations and handoff conventions.

Keep `AGENTS.md` concise. Move detailed guides to referenced docs.

## llms.txt Shape

Use `llms.txt` as a compact index:

```markdown
# Project Name

> One-line project description.

## Core

- [README](README.md): setup, commands, architecture
- [Agent Rules](AGENTS.md): agent constraints and validation
- [API](docs/api.md): endpoints and contracts
```

Include paths and purpose. Avoid long prose.

## Codebase Contracts

Make contracts discoverable:

- Centralize schemas, route definitions, CLI command specs, and environment variable templates.
- Prefer typed APIs and structured parsing over ad hoc strings.
- Keep public interfaces stable or document breaking changes.
- Add focused tests around behavior agents are likely to modify.
- Use clear package scripts for common validation commands.

## Agent-Friendly Implementation Patterns

- Keep project scripts reproducible from a clean checkout.
- Provide `.env.example` with placeholders only.
- Put generated outputs, caches, logs, local DBs, and dependency folders in `.gitignore`.
- Use deterministic fixtures for tests.
- Keep long-running services documented with port, command, expected health endpoint, and shutdown behavior.
- Document local-only assumptions separately from portable project behavior.

## Review Checklist

Before calling a repo agent-ready:

- `README.md`, `AGENTS.md`, or `llms.txt` points to the real commands.
- Commands were validated or clearly marked unvalidated.
- Secret hygiene was checked.
- Tests/builds/smoke paths exist or the absence is documented.
- Future agents can identify the project boundary and current context note.
