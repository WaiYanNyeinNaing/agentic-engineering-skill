# Agentic Engineering Skill

Reusable Codex skill for high-standard agentic engineering: context engineering, validation, tooling hygiene, agent-friendly codebase documentation, and compound engineering coordination.

## What It Does

- Provides a compact `SKILL.md` that agents can load at the start of serious engineering work.
- Splits detailed practice into focused references so agents load only the guidance they need.
- Defines an auditable loop: orient, plan, operate, validate, persist context, and hand off cleanly.
- Helps future agents write safer `AGENTS.md`, `README.md`, `llms.txt`, handoff notes, validation gates, and multi-agent task packets.
- Keeps secrets, local runtime values, and workspace-specific facts out of reusable public guidance.

## Repository Layout

```text
.
├── SKILL.md
├── README.md
├── AGENTS.md
├── llms.txt
├── agents/
│   └── openai.yaml
└── references/
    ├── agentic-codebase.md
    ├── agentic-tooling.md
    ├── agentic-validation.md
    ├── compound-engineering.md
    └── context-engineering.md
```

## Install

Copy this repository folder into a Codex skills directory:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/WaiYanNyeinNaing/agentic-engineering-skill.git ~/.agents/skills/agentic-engineering
```

If your Codex installation uses another skill root, clone or copy the folder there instead. The skill folder name should remain `agentic-engineering`.

## Usage

Invoke the skill explicitly when starting a substantial engineering session:

```text
Use $agentic-engineering to plan, validate, and document this engineering session.
```

The agent should read `SKILL.md` first, then load only the relevant reference files:

- `references/context-engineering.md` for durable context notes and handoffs.
- `references/agentic-validation.md` for test, build, smoke, endpoint, UI, and cleanup gates.
- `references/agentic-tooling.md` for tool choice, shell hygiene, Git, browser checks, secrets, and subagents.
- `references/agentic-codebase.md` for `README.md`, `AGENTS.md`, `llms.txt`, and codebase contracts.
- `references/compound-engineering.md` for multi-component and multi-agent work.

## Environment Variables

This repository does not require environment variables.

Do not add real credentials, local machine paths, private access notes, `.env*` files, SSH keys, tokens, or personal runtime endpoints to this repo. Keep workspace-specific runtime facts in that workspace's own `AGENTS.md` or private context notes.

## Validation

Validate the skill structure with the Codex skill validator:

```bash
python3 /path/to/skill-creator/scripts/quick_validate.py /path/to/agentic-engineering-skill
```

The validator imports `yaml`, so run it with a Python environment that has PyYAML installed.

Recommended pre-publish checks:

```bash
rg -n "password|token|secret|private key|api[_-]?key|/Users/|/root/|\\.env" .
git diff --check
```

Validation performed for this publication:

- Skill validator passed.
- Markdown and Git whitespace check passed.
- Targeted secret/local-path scan passed after removing workspace-specific examples from the publish copy.

## Scope

Keep:

- Portable agentic engineering workflow.
- Generic validation and tooling standards.
- Agent-friendly documentation patterns.
- Public-safe examples.

Exclude:

- Project-specific policies.
- Personal paths or names.
- Private workspace notes.
- Runtime endpoints, model aliases, credentials, SSH details, tokens, and `.env*` contents.

## Agent Handoff

Future agents should start with [AGENTS.md](AGENTS.md), then use [llms.txt](llms.txt) as the compact repo map. Keep `SKILL.md` concise and put detailed guidance in `references/`.

## Acknowledgments

The agentic engineering breakdown and practices in this skill were inspired by the video [What is Agentic AI Engineering (Meta Staff Engineer Explains)](https://www.youtube.com/watch?v=FqPwHHrN1bg).
