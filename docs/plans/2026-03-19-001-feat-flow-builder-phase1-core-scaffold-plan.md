---
title: "feat: Flow Builder Phase 1 - Core Scaffold & Key Agents"
type: feat
status: completed
date: 2026-03-19
origin: docs/brainstorms/2026-03-19-flow-builder-requirements.md
---

# Flow Builder Phase 1: Core Scaffold & Key Agents

## Overview

Build the foundational layer of the Flow Builder — a compound engineering plugin that generates project-specific AI workflows. Given a project description (e.g., "Czech language learning app"), the system interactively discovers what agents are needed, generates the complete flow (agents, skills, CLAUDE.md), and outputs it as either a standalone plugin or in-project structure.

This is Phase 1 of 3 (see origin: `docs/brainstorms/2026-03-19-flow-builder-requirements.md`). Phase 2 adds the evaluation pipeline; Phase 3 adds the self-improvement loop. Phase 1 is independently useful.

## Problem Statement / Motivation

Creating a project-specific compound engineering flow today requires deep knowledge of the plugin structure, manual agent authoring, and wiring everything together by hand. This limits the approach to developers who've studied the compound engineering plugin extensively. The Flow Builder democratizes this by automating the generation of domain-specific flows through an interactive brainstorm.

## Proposed Solution

A Claude Code plugin (`flow-builder`) with:
- **2 agents**: flow-architect (brainstorm + roster), agent-generator (writes agent files)
- **3 skills**: fb:init (orchestrates full flow creation), fb:add-agent (adds agent to existing flow), fb:scaffold (background knowledge for structure generation)
- **Templates**: reference files for agent format, plugin structure, CLAUDE.md patterns

## Technical Approach

### Plugin Structure

```
workflow-builder-claude/
├── .claude-plugin/
│   └── plugin.json
├── CLAUDE.md                          # Plugin instructions
├── AGENTS.md                          # Development conventions
├── README.md
├── agents/
│   ├── workflow/
│   │   ├── flow-architect.md          # Interactive brainstorm + roster agent
│   │   └── agent-generator.md         # Writes agent instruction files
├── skills/
│   ├── fb-init/
│   │   ├── SKILL.md                   # Main orchestration command
│   │   └── references/
│   │       ├── plugin-structure.md    # Plugin format reference
│   │       ├── agent-format.md        # Agent file format reference
│   │       └── claude-md-patterns.md  # CLAUDE.md generation patterns
│   ├── fb-add-agent/
│   │   └── SKILL.md                   # Add agent to existing flow
│   └── fb-scaffold/
│       └── SKILL.md                   # Background knowledge: folder structures
├── templates/
│   ├── plugin-json.template.md        # plugin.json template
│   ├── agent.template.md              # Agent file template
│   ├── skill.template.md              # Skill file template
│   └── claude-md.template.md          # CLAUDE.md template
└── docs/
    ├── brainstorms/
    └── plans/
```

### Implementation Phases

#### Phase 1.1: Plugin Skeleton

**Tasks:**
- [ ] Create `.claude-plugin/plugin.json` with name, version, description
- [ ] Create `CLAUDE.md` with plugin development instructions
- [ ] Create `AGENTS.md` with contribution conventions
- [ ] Create `README.md` with usage instructions

**Files:**

`.claude-plugin/plugin.json`:
```json
{
  "name": "flow-builder",
  "version": "0.1.0",
  "description": "Generate project-specific AI workflows with specialized agents. Interactive brainstorm discovers what agents your project needs, then generates a complete compound engineering flow.",
  "author": {
    "name": "Ahmed Hasaad"
  },
  "license": "MIT"
}
```

#### Phase 1.2: Template Reference Files

**Tasks:**
- [ ] Create `templates/plugin-json.template.md` — minimal plugin.json for generated plugins
- [ ] Create `templates/agent.template.md` — agent file format with YAML frontmatter, examples block, role description, responsibilities, output format
- [ ] Create `templates/skill.template.md` — skill file format with frontmatter options
- [ ] Create `templates/claude-md.template.md` — CLAUDE.md template with sections for project context, agent roster, workflow instructions, conventions

**Design decisions:**
- Templates are markdown files with placeholder tokens (e.g., `{{PROJECT_NAME}}`, `{{AGENT_NAME}}`) that the agent-generator reads and fills
- Templates live in `templates/` rather than `skills/*/references/` because they're shared across multiple skills
- (see origin: `docs/brainstorms/2026-03-19-flow-builder-requirements.md` — R2 dual output format)

#### Phase 1.3: Flow Architect Agent

**Tasks:**
- [ ] Create `agents/workflow/flow-architect.md`

**Agent design:**

The flow architect is the core brain of the system. It handles the interactive brainstorm that discovers project needs. Its responsibilities:

1. **Understand the project** — Ask about the domain, goals, target users, technical stack, and constraints
2. **Identify agent roles** — Determine which domain experts and process roles are needed
3. **Build the roster** — For each role, define: name, category (domain/process), description, key responsibilities, how it interacts with other agents
4. **Propose the workflow** — How agents work together in the plan-work-review-compound loop
5. **Output a structured roster document** — Machine-readable roster that the agent-generator can consume

**Output format** (roster document):
```markdown
# Project Flow Roster: {{PROJECT_NAME}}

## Project Context
- Domain: {{DOMAIN}}
- Stack: {{STACK}}
- Description: {{DESCRIPTION}}

## Agent Roster

### {{AGENT_NAME}}
- Category: domain-expert | process
- Description: {{DESCRIPTION}}
- Responsibilities:
  - {{RESPONSIBILITY_1}}
  - {{RESPONSIBILITY_2}}
- Interacts with: {{OTHER_AGENTS}}
- Output format: {{EXPECTED_OUTPUT}}

## Workflow
- Plan: {{WHICH_AGENTS_PLAN}}
- Work: {{WHICH_AGENTS_WORK}}
- Review: {{WHICH_AGENTS_REVIEW}}
- Compound: {{WHICH_AGENTS_COMPOUND}}
```

**Key behavior:**
- Uses AskUserQuestion for interactive brainstorm (one question at a time, multiple choice when natural)
- Starts broad (project domain, goals) then narrows (specific roles, interactions)
- Proposes a default roster based on project type, lets user adjust
- Always includes at minimum: a domain expert, a developer agent, and a reviewer agent
- Saves roster to `docs/rosters/` in the target project

#### Phase 1.4: Agent Generator Agent

**Tasks:**
- [ ] Create `agents/workflow/agent-generator.md`

**Agent design:**

The agent generator takes a roster document and produces agent instruction files. For each agent in the roster:

1. **Read the roster entry** — name, category, responsibilities, interactions
2. **Read the agent template** — from `templates/agent.template.md`
3. **Generate the agent file** — Fill in the template with project-specific content
4. **Tailor the instructions** — Write role-specific guidance, examples, output format based on the agent's responsibilities
5. **Handle cross-references** — When agents interact, include instructions like "Consult the {{DOMAIN_EXPERT}} agent for domain-specific decisions" using role names, not file paths

**Key behavior:**
- Reads the agent template for format compliance
- Generates agents one at a time, writing each file before moving to the next
- Uses the `model: inherit` frontmatter so agents use whatever model the user has configured
- Includes 2-3 example interactions per agent
- For domain expert agents: emphasizes domain knowledge, accuracy, terminology
- For process agents (PM, QA, PO): emphasizes workflow, checklists, standards

#### Phase 1.5: fb:init Skill (Main Orchestration)

**Tasks:**
- [ ] Create `skills/fb-init/SKILL.md`
- [ ] Create `skills/fb-init/references/plugin-structure.md`
- [ ] Create `skills/fb-init/references/agent-format.md`
- [ ] Create `skills/fb-init/references/claude-md-patterns.md`

**Skill design:**

`/fb:init` is the main entry point. It orchestrates the full flow creation:

```
/fb:init Build a Czech language learning app
```

**Workflow:**

1. **Ask output format** — Standalone plugin or in-project? Target path?
2. **Launch flow architect** — Spawn the flow-architect agent as a subagent to run the interactive brainstorm and produce a roster
3. **Review roster** — Present the roster to the user for approval (human gate from R7)
4. **Scaffold structure** — Create the folder structure at the target path based on output format choice
5. **Generate agents** — Spawn the agent-generator agent to produce all agent files from the roster
6. **Generate CLAUDE.md** — Create a CLAUDE.md that wires agents into a coherent workflow
7. **Generate basic skills** — Create the project's own plan/work/review/compound skills that reference its agents
8. **Summary** — Present what was created and next steps

**Frontmatter:**
```yaml
name: fb:init
description: Generate a project-specific AI workflow with specialized agents. Use when starting a new project and wanting to create a custom compound engineering flow.
argument-hint: "[project description]"
disable-model-invocation: true
```

#### Phase 1.6: fb:add-agent Skill

**Tasks:**
- [ ] Create `skills/fb-add-agent/SKILL.md`

**Skill design:**

`/fb:add-agent` adds a new agent to an existing flow:

```
/fb:add-agent Add a database expert to help with schema design
```

**Workflow:**

1. **Detect existing flow** — Find the roster document and current agent files
2. **Brainstorm the new role** — Brief interactive clarification of the new agent's purpose
3. **Generate agent file** — Use agent-generator to create the new agent
4. **Update roster** — Add the new agent to the roster document
5. **Update CLAUDE.md** — Add the new agent to the workflow instructions
6. **Present for approval** — Show what was added

**Frontmatter:**
```yaml
name: fb:add-agent
description: Add a new specialized agent to an existing project flow. Use when you need a new role in your workflow.
argument-hint: "[agent description]"
disable-model-invocation: true
```

#### Phase 1.7: fb:scaffold Skill (Background Knowledge)

**Tasks:**
- [ ] Create `skills/fb-scaffold/SKILL.md`

**Skill design:**

Background knowledge skill (not user-invocable) that provides folder structure patterns. Used by fb:init during scaffolding.

**Contains:**
- Standalone plugin structure (with `.claude-plugin/plugin.json`)
- In-project structure (`.claude/skills/`, `.claude/commands/`)
- How to handle existing CLAUDE.md content (append a section, don't overwrite)
- Conflict resolution: warn if files already exist, ask before overwriting

**Frontmatter:**
```yaml
name: fb-scaffold
description: Background knowledge for project flow folder structures. Provides patterns for standalone plugin and in-project output formats.
user-invocable: false
```

### Generated Output Structures

**Standalone plugin** (for a "Czech Language App" project):
```
czech-app-flow/
├── .claude-plugin/
│   └── plugin.json
├── CLAUDE.md
├── agents/
│   ├── domain/
│   │   └── czech-language-expert.md
│   ├── process/
│   │   ├── project-manager.md
│   │   ├── ux-designer.md
│   │   └── qa-engineer.md
│   ├── development/
│   │   └── developer.md
│   └── review/
│       └── product-owner.md
├── skills/
│   ├── project-plan/
│   │   └── SKILL.md
│   ├── project-work/
│   │   └── SKILL.md
│   ├── project-review/
│   │   └── SKILL.md
│   └── project-compound/
│       └── SKILL.md
└── docs/
    └── rosters/
        └── czech-app-roster.md
```

**In-project** structure:
```
target-project/
├── CLAUDE.md                    # Appended with flow instructions
├── .claude/
│   ├── agents/
│   │   ├── czech-language-expert.md
│   │   ├── project-manager.md
│   │   └── ...
│   └── skills/
│       ├── project-plan/
│       │   └── SKILL.md
│       └── ...
└── docs/
    └── rosters/
        └── czech-app-roster.md
```

## Acceptance Criteria

### Functional Requirements

- [ ] `/fb:init "Czech language learning app"` produces a complete flow with domain + process agents
- [ ] Interactive brainstorm asks about domain, goals, stack, and roles — one question at a time
- [ ] User can choose standalone plugin or in-project output format
- [ ] Generated agent files have valid YAML frontmatter, examples, role instructions, and output format
- [ ] Generated CLAUDE.md wires all agents into a plan-work-review-compound loop
- [ ] `/fb:add-agent "database expert"` adds a new agent to an existing flow and updates roster + CLAUDE.md
- [ ] Generated plugin is installable via Claude Code (`claude /plugin install <path>`)
- [ ] Roster document is saved and can be referenced later

### Quality Gates

- [ ] All generated agent files follow the format in `templates/agent.template.md`
- [ ] All generated skill files have proper frontmatter per the skill spec
- [ ] CLAUDE.md references agents by role name, not file path
- [ ] No hardcoded project names — all templates use placeholder tokens

## Deferred Questions (Resolved)

From origin document:

- **[R2] Minimal plugin.json**: Only `name`, `version`, `description` are required. Author and license are optional. No `mcpServers` unless the project needs external tools.
- **[R3] Agent coupling**: Agents reference each other by role name (e.g., "consult the Czech language expert") not by file path. This keeps agents portable and readable. The CLAUDE.md is the wiring layer that maps role names to agent files.
- **[R2] In-project conflicts**: For CLAUDE.md, append a clearly marked section rather than overwriting. For skills/agents, warn if files exist and ask before overwriting. Never silently overwrite.

## Deferred to Phase 2

- Agent reviewer static analysis (R5)
- Dry-run simulation with sample tasks (R6)
- Formal human approval workflow beyond basic "review and confirm" (R7)

## Deferred to Phase 3

- Auto-evaluation after work cycles (R8)
- Instruction updating based on lessons learned (R9)
- On-demand evaluation command (R10)

## Implementation Order

Execute in this order to maintain a working system at each step:

1. **Plugin skeleton** (Phase 1.1) — establishes the repo structure
2. **Templates** (Phase 1.2) — reference material for agents
3. **Flow architect agent** (Phase 1.3) — the brain; can be tested standalone
4. **Agent generator agent** (Phase 1.4) — produces files; can be tested with a manual roster
5. **fb:scaffold skill** (Phase 1.7) — background knowledge needed by fb:init
6. **fb:init skill** (Phase 1.5) — orchestrates everything; depends on all above
7. **fb:add-agent skill** (Phase 1.6) — incremental addition; depends on existing flow

## Sources & References

### Origin

- **Origin document:** [docs/brainstorms/2026-03-19-flow-builder-requirements.md](docs/brainstorms/2026-03-19-flow-builder-requirements.md) — Key decisions carried forward: interactive brainstorm over templates, dual output format, phased execution, three-gate evaluation (Phase 2)

### Internal References

- Compound engineering plugin structure: `~/.claude/plugins/cache/compound-engineering-plugin/compound-engineering/2.45.0/`
- Agent format reference: `agents/review/code-simplicity-reviewer.md` (clean example)
- Skill format reference: `skills/create-agent-skills/SKILL.md` (comprehensive spec)
- Plugin JSON reference: `.claude-plugin/plugin.json`
- AGENTS.md conventions: `AGENTS.md` (naming, structure, compliance checklist)
