# Context Engineering

## Purpose

Context engineering is the practice of making future agent sessions cheaper, safer, and more accurate by storing durable project memory in the right place.

The goal is not to save everything. Save the smallest set of facts that lets the next agent rebuild the current state without rereading the entire world.

## What To Store

Store durable, reusable facts:

- Project boundary, active repo, and important paths.
- Architecture decisions and why they were chosen.
- Validated setup, test, build, run, and deploy commands.
- Runtime facts: ports, model aliases, service names, canonical binaries, local endpoints.
- Data contracts, API contracts, schema assumptions, and user-facing workflow contracts.
- Known blockers, unresolved questions, and recovery paths.
- Handoff state after multi-agent or multi-session work.

Do not store:

- Real secrets, tokens, passwords, private keys, cookie values, or raw `.env` contents.
- Large raw logs, dependency dumps, generated build output, or screenshots unless they are the durable artifact.
- Speculation that was not validated.
- Duplicated docs that already live in the repo.
- Loose scratch notes in project roots when a context folder exists.

## Storage Layers

Use a hybrid hierarchy:

1. Inline governance: `AGENTS.md`, `README.md`, and `llms.txt` for rules that every agent must see early.
2. Local retrieval: `docs/`, `Context_data/`, `references/`, or project notes for details loaded only when needed.
3. External retrieval: official docs, source repos, issue trackers, and current web sources only when local context is missing or likely stale.

Keep the always-loaded layer compact. Move detailed material to referenced files.

## Workspace Context Convention

When a workspace defines a context policy, follow it before creating notes. A good default is:

- Keep root-level documentation limited to stable entrypoints such as `README.md`, `AGENTS.md`, and `llms.txt`.
- Store context notes under a dedicated context directory such as `Context_data/<project-slug>/active/` or `Context_data/<project-slug>/history/`.
- Use lowercase kebab-case project slugs.
- Use dated filenames: `YYYY-MM-DD__<topic>.md`.
- Put lifecycle state in the folder path, not the filename.
- Update any workspace context index when the note is relevant to future sessions.

Use this front matter:

```yaml
---
date: YYYY-MM-DD
project: project-slug
scope: /absolute/project/or/workspace/path
topic: short-topic
status: active
related_paths:
  - /absolute/path
---
```

## Lifecycle

Before work:

- Read the current active note for the project/topic when one exists.
- Prefer updating an existing active note over creating duplicates.
- If no real durable note is needed, do not create one.

During work:

- Record only decisions and evidence that remain useful after the session.
- Keep raw command output out of the note unless the exact output is the artifact.
- Use absolute paths for local references.

After work:

- Move completed notes from `active/` to `history/` when the session closes.
- Update any index that points to current or latest closed notes.
- Make the status match reality: `active`, `blocked`, `closed`, `superseded`, or another clear local convention.

## Compression Rules

- Prefer path maps, command names, and decision summaries over prose transcripts.
- Put critical warnings at the top of governance docs.
- Put detailed examples in references, not inline policy.
- Use negative constraints when they prevent recurring mistakes.
- Write for retrieval: descriptive headings, self-contained sections, and stable file paths.
