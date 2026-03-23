# Flow Builder Plugin Development

## Directory Structure

```
agents/
└── workflow/        # Workflow orchestration agents
    ├── flow-architect.md       # Interactive brainstorm + roster
    ├── agent-generator.md      # Writes agent instruction files
    ├── agent-reviewer.md       # Static quality analysis
    ├── dry-run-simulator.md    # Dynamic testing with sample tasks
    ├── codebase-auditor.md     # Scans existing codebases for structure and issues
    ├── flow-evaluator.md       # Reference: agent performance assessment patterns
    ├── instruction-updater.md  # Reference: instruction change patterns
    └── lessons-documenter.md   # Reference: knowledge capture patterns

skills/
├── fb-init/         # Main flow creation orchestrator
├── fb-add-agent/    # Add agent to existing flow
├── fb-scaffold/     # Background knowledge for folder structures
└── fb-check-agents/ # Quality check: static review + dry-run + approval

templates/           # Shared templates for generated output
```

## Naming Conventions

- Skills use `fb-` prefix (short for flow-builder) in directory names
- Slash commands use `fb:` prefix (e.g., `/fb:init`)
- Agent files use kebab-case: `flow-architect.md`
- Template files use `.template.md` suffix

## Agent File Format

Every agent file must have:
- YAML frontmatter with `name`, `description`, `model: inherit`
- Examples block with 2-3 realistic usage scenarios
- Clear role description and responsibilities
- Defined output format

## Skill File Format

Every SKILL.md must have:
- YAML frontmatter with `name` and `description`
- `disable-model-invocation: true` for commands with side effects
- `user-invocable: false` for background knowledge skills
- Reference files linked with proper markdown links

## Tool Selection

- Use native file-search/glob, content-search, and file-read tools
- Avoid shell commands for routine file operations
- One simple shell command at a time when shell is necessary
