# Flow Builder Plugin Development

## Directory Structure

```
agents/
└── workflow/        # Workflow orchestration agents
    ├── flow-architect.md
    ├── agent-generator.md
    ├── agent-reviewer.md
    ├── dry-run-simulator.md
    ├── flow-evaluator.md
    ├── instruction-updater.md
    └── lessons-documenter.md

skills/
├── fb-init/         # Main flow creation orchestrator
├── fb-add-agent/    # Add agent to existing flow
├── fb-scaffold/     # Background knowledge for folder structures
├── fb-review-agent/ # Static quality analysis
├── fb-test-agent/   # Dry-run simulation testing
├── fb-approve/      # Full evaluation pipeline
├── fb-evaluate/     # On-demand performance evaluation
└── fb-compound/     # Full compound loop (evaluate + document + update)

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
