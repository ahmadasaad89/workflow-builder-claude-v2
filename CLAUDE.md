# Flow Builder Plugin

A meta-system for generating project-specific AI workflows with specialized agents.

## What This Plugin Does

Given a project description, the Flow Builder:
1. Interactively discovers what agents the project needs (domain experts + process roles)
2. Generates a complete folder structure (standalone plugin or in-project)
3. Creates agent instruction files for each role
4. Wires everything into a plan-work-review-compound loop via CLAUDE.md

## Commands

- `/fb:init [project description]` — Generate a new project-specific workflow from scratch
- `/fb:add-agent [agent description]` — Add a new agent to an existing workflow
- `/fb:evaluate [agent or 'all']` — Evaluate agent performance and propose improvements
- `/fb:compound [context]` — Full compound loop: evaluate, document lessons, apply improvements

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
