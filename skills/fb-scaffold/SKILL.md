---
name: fb-scaffold
description: Background knowledge for project flow folder structures. Provides patterns for standalone plugin and in-project output formats. Use when generating folder structures for new project flows.
user-invocable: false
---

# Flow Scaffold Patterns

Reference knowledge for creating project flow folder structures. Used internally by the fb:init skill.

## Standalone Plugin Structure

When the user chooses standalone plugin output, create this structure at the target path:

```
{{PROJECT_SLUG}}/
├── .claude-plugin/
│   └── plugin.json              # Required: name, version, description
├── CLAUDE.md                     # Wires agents into compound loop
├── agents/
│   ├── domain/                   # Domain expert agents
│   │   └── {{domain-agent}}.md
│   ├── process/                  # Process agents (PM, PO, QA)
│   │   └── {{process-agent}}.md
│   ├── development/              # Development agents
│   │   └── {{dev-agent}}.md
│   └── review/                   # Review agents
│       └── {{review-agent}}.md
├── skills/
│   ├── project-plan/
│   │   └── SKILL.md              # Plan phase orchestration
│   ├── project-work/
│   │   └── SKILL.md              # Work phase orchestration
│   ├── project-review/
│   │   └── SKILL.md              # Review phase orchestration
│   └── project-compound/
│       └── SKILL.md              # Compound phase orchestration
└── docs/
    └── rosters/
        └── {{project-slug}}-roster.md
```

### Required Files

1. `.claude-plugin/plugin.json` — Use the plugin-json template
2. `CLAUDE.md` — Use the claude-md template
3. At least one agent in each required category (domain, development, review)
4. At least the four project phase skills — **each as a directory with `SKILL.md` inside** (e.g., `skills/project-plan/SKILL.md`). Never create skills as flat `.md` files — they won't be discovered.

### plugin.json Minimal Structure

```json
{
  "name": "{{project-slug}}",
  "version": "0.1.0",
  "description": "AI workflow for {{project description}}"
}
```

## In-Project Structure

When the user chooses in-project output, create files inside the target project's existing structure:

```
{{TARGET_PROJECT}}/
├── CLAUDE.md                     # Append flow section (don't overwrite!)
├── .claude/
│   ├── agents/                   # Flat structure for in-project
│   │   ├── {{agent-1}}.md
│   │   ├── {{agent-2}}.md
│   │   └── ...
│   └── skills/
│       ├── project-plan/
│       │   └── SKILL.md
│       ├── project-work/
│       │   └── SKILL.md
│       ├── project-review/
│       │   └── SKILL.md
│       └── project-compound/
│           └── SKILL.md
└── docs/
    └── rosters/
        └── {{project-slug}}-roster.md
```

### Key Differences from Standalone

- No `.claude-plugin/plugin.json` (not a plugin)
- Agents go in `.claude/agents/` (flat, no category subdirectories)
- Skills go in `.claude/skills/`
- CLAUDE.md is **appended to**, not replaced

## Conflict Resolution

### Existing CLAUDE.md

If the target project already has a CLAUDE.md:
1. Read the existing content
2. Append a new section with a clear header: `## Flow Builder: {{Project Name}}`
3. Never overwrite existing content
4. If a Flow Builder section already exists, ask the user before updating

### Existing Agent/Skill Files

If files already exist at the target paths:
1. List the conflicting files
2. Ask the user: "These files already exist. Overwrite, rename, or skip?"
3. Never silently overwrite

### Existing .claude Directory

If `.claude/` already has agents or skills:
1. Check for name conflicts
2. Merge new files alongside existing ones
3. Do not modify existing files unless explicitly asked

## Scaffolding Checklist

Before completing scaffolding, verify:
- [ ] All directories created
- [ ] plugin.json valid (standalone only)
- [ ] CLAUDE.md created or appended
- [ ] Agent directories match the roster's agent categories
- [ ] Skill directories created for all four phases
- [ ] Roster document location prepared (docs/rosters/)
- [ ] No existing files silently overwritten
