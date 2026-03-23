# Flow Builder Plugin

A meta-system for generating project-specific AI workflows with specialized agents.

## What This Plugin Does

Given a project description (new or existing), the Flow Builder:
1. Interactively discovers what agents the project needs (domain experts + process roles)
2. For existing projects: audits the codebase, triages findings, and fixes issues before generating
3. Generates a complete folder structure (standalone plugin or in-project)
4. Creates agent instruction files for each role (grounded in real project context for existing codebases)
5. Wires everything into a plan-work-review-compound loop via CLAUDE.md

## Commands

- `/fb:init [project description]` — Generate a workflow for a new project or existing codebase
- `/fb:add-agent [agent description]` — Add a new agent to an existing workflow
- `/fb:check-agents [agent name or 'all']` — Run quality checks on generated agents (static review + dry-run + approval)

## Key Conventions

- Agents reference each other by role name, not file path
- CLAUDE.md is the wiring layer that maps roles to the compound engineering loop
- Templates in `templates/` use `{{PLACEHOLDER}}` tokens
- Generated agents use `model: inherit` so they respect the user's model choice
- All generated files follow the Claude Code skill spec (YAML frontmatter + markdown body)

## Development

- Agents live in `agents/` organized by category (workflow/)
- Skills live in `skills/` with SKILL.md entry points
- Templates live in `templates/` and are shared across skills
- Reference files go in `skills/<name>/references/`
