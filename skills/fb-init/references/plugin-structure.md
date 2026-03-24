# Plugin Structure Reference

Reference for the Claude Code plugin structure used when generating standalone project flows.

## Minimal Plugin Requirements

A valid Claude Code plugin needs:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json    # Required
├── CLAUDE.md          # Recommended (agent instructions)
├── agents/            # Agent instruction files
│   └── *.md
└── skills/            # Skill directories
    └── skill-name/
        └── SKILL.md
```

## plugin.json

Minimal required fields:

```json
{
  "name": "plugin-name",
  "version": "0.1.0",
  "description": "What this plugin does"
}
```

Optional fields:
- `author`: `{ "name": "...", "email": "...", "url": "..." }`
- `license`: License identifier (e.g., "MIT")
- `homepage`: URL to project homepage
- `repository`: URL to source repository
- `keywords`: Array of discovery keywords
- `mcpServers`: MCP server configurations (only if needed)

## Agent File Placement

Organize agents by category:

```
agents/
├── domain/        # Subject matter experts
├── process/       # PM, PO, QA roles
├── development/   # Implementation roles
├── review/        # Quality review roles
└── workflow/      # Orchestration agents
```

Each agent is a single `.md` file with YAML frontmatter.

## Skill File Placement

**CRITICAL:** Each skill MUST be a directory containing a `SKILL.md` file. Claude Code discovers skills by looking for `SKILL.md` inside subdirectories of `skills/`. A flat file like `skills/my-skill.md` will NOT be discovered and the command will fail with "Unknown skill".

```
skills/
├── skill-name/
│   ├── SKILL.md           # Entry point (required) — must be named exactly SKILL.md
│   └── references/        # Supporting files (optional)
│       └── reference.md
```

**Never** create skills as flat files:
```
skills/skill-name.md              ❌ NOT discovered
skills/skill-name/SKILL.md        ✅ Correct
```

## Generated Phase Skills

Every project flow should include four phase skills:

| Skill | Purpose | Frontmatter |
|-------|---------|-------------|
| `project-plan` | Orchestrate planning with domain + process agents | `disable-model-invocation: true` |
| `project-work` | Execute implementation with dev agents | `disable-model-invocation: true` |
| `project-review` | Run reviews with review agents | `disable-model-invocation: true` |
| `project-compound` | Capture learnings and update instructions | `disable-model-invocation: true` |

## Installation

Once generated, a standalone plugin can be installed with:

```bash
claude /plugin install /path/to/plugin-name
```
