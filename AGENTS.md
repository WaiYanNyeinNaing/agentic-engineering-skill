# Agentic Engineering Skill Repo

## Critical Rules

- Do not commit secrets, credentials, local private paths, SSH details, tokens, `.env*` files, or private workspace notes.
- Keep this repo portable. Workspace-specific runtime facts belong in that workspace's own `AGENTS.md` or private context notes.
- Keep `SKILL.md` concise. Put detailed guidance in `references/`.
- Validate the skill before publishing or changing frontmatter.

## Commands

Validate skill structure:

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py .
```

Use a Python environment with PyYAML installed; the validator imports `yaml`.

Check for common sensitive or local-only strings:

```bash
rg -n "password|token|secret|private key|api[_-]?key|/Users/|/root/|\\.env" .
```

Check Git whitespace:

```bash
git diff --check
```

## Project Map

- `SKILL.md` - skill trigger metadata and core workflow.
- `agents/openai.yaml` - optional UI metadata for Codex skill lists.
- `references/context-engineering.md` - durable context storage guidance.
- `references/agentic-validation.md` - validation loop and evidence matrix.
- `references/agentic-tooling.md` - tool, shell, Git, browser, secret, and subagent hygiene.
- `references/agentic-codebase.md` - agent-friendly repo documentation standards.
- `references/compound-engineering.md` - multi-component and multi-agent coordination.
- `README.md` - human-facing overview, install, usage, validation, and scope.
- `llms.txt` - compact machine-readable repo map.

## Documentation Contract

- README explains purpose, install, usage, validation, and scope.
- AGENTS.md gives future coding agents exact rules and commands.
- llms.txt stays short and path-focused.
- Reference files must remain portable and public-safe.

## Validation Gate

Before publishing or merging changes:

1. Run the skill validator.
2. Run the sensitive-string scan.
3. Run `git diff --check`.
4. Inspect any scan hits and remove private or workspace-specific details.

Do not claim validation passed unless the commands actually ran.
