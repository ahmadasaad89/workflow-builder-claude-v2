---
name: fb:init
description: Generate a project-specific AI workflow with specialized agents. Use when starting a new project and wanting to create a custom compound engineering flow with domain experts and process agents.
argument-hint: "[project description]"
disable-model-invocation: true
---

# Flow Builder: Initialize Project Flow

Generate a complete, project-specific AI workflow from a project description. This command interactively discovers what agents your project needs, then generates the full flow — agents, skills, CLAUDE.md — ready to use.

## Project Description

<project_description> $ARGUMENTS </project_description>

**If the project description above is empty, ask the user:** "What project would you like to create a flow for? Describe the project, its domain, and what you're trying to build."

Do not proceed until you have a project description.

## Workflow

### Step 1: Choose Output Format

Use the platform's blocking question tool (AskUserQuestion in Claude Code) to ask:

**Question:** "Where should the generated flow live?"

**Options:**
1. **Standalone plugin (Recommended)** — A complete plugin directory you can install anywhere via `claude /plugin install <path>`
2. **In-project** — Files placed directly in your project's `.claude/` directory

Then ask for the target path:
- For standalone: "Where should I create the plugin directory?" (default: current directory + project slug)
- For in-project: "What's the path to your project?" (default: current directory)

### Step 2: Interactive Brainstorm

IMPORTANT: This step is a conversation, not a single generation. The brainstorm asks the user questions one at a time using AskUserQuestion and waits for each answer before proceeding.

Run the brainstorm directly (do NOT spawn as a background subagent — this requires user interaction):

1. Ask about the project **domain** — one question with multiple choice options derived from the project description
2. Wait for the answer. Then ask about the **primary goal** — options based on domain
3. Wait for the answer. Then ask about **target users** — options based on domain + goal
4. Wait for the answer. Then ask about **technical stack** — suggest appropriate stacks
5. Wait for the answer. Then ask about **special needs** — domain-specific concerns (multiSelect)
6. Wait for the answer. Then ask about **team size** — Lean/Standard/Comprehensive

After all questions are answered, use the answers to design the agent roster following the flow-architect agent's instructions.

Each question MUST use AskUserQuestion with 2-4 options. Do not batch questions. Do not skip ahead.

### Step 3: Review Roster

After the flow architect produces a roster, present it to the user for approval.

Display the roster in a readable format:

```
Proposed Agent Roster for: [Project Name]

| Agent | Category | Key Responsibility |
|-------|----------|--------------------|
| [name] | [category] | [one-line description] |
| ...   | ...      | ...                |

Workflow:
- Plan: [agents involved]
- Work: [agents involved]
- Review: [agents involved]
- Compound: [agents involved]
```

Ask: "Does this roster look right? You can approve, add/remove agents, or adjust roles."

Do not proceed until the user explicitly approves the roster.

### Step 4: Scaffold Structure

Load the `fb-scaffold` skill for folder structure patterns.

Based on the output format chosen in Step 1:
- **Standalone**: Create the plugin directory structure with `.claude-plugin/plugin.json`
- **In-project**: Create `.claude/agents/` and `.claude/skills/` directories

Handle conflicts per the scaffold skill's conflict resolution rules.

Create the directory structure but do not create agent/skill files yet — that happens in the next steps.

### Step 5: Generate Agent Files

Spawn the **agent-generator** agent to produce agent instruction files for each agent in the approved roster.

Pass to the agent-generator:
- The approved roster document
- The target directory path
- The output format (standalone or in-project)
- The agent template from [agent-format.md](./references/agent-format.md)

The agent-generator writes each agent file to the appropriate location:
- Standalone: `agents/{category}/{agent-name}.md`
- In-project: `.claude/agents/{agent-name}.md`

### Step 6: Generate CLAUDE.md

Using the CLAUDE.md template patterns from [claude-md-patterns.md](./references/claude-md-patterns.md), generate a CLAUDE.md that:

1. Describes the project context (domain, stack, users)
2. Lists all agents with their roles
3. Defines the workflow — which agents participate in each phase (plan/work/review/compound)
4. Sets project conventions based on the stack and domain
5. References agents by role name, not file path

For standalone output: Create a new CLAUDE.md at the plugin root.
For in-project output: Append a `## Flow Builder: [Project Name]` section to the existing CLAUDE.md.

### Step 7: Generate Phase Skills

Create four skills for the project's compound engineering loop:

1. **project-plan** — Orchestrates the plan phase with the roster's planning agents
2. **project-work** — Orchestrates the work phase with development agents
3. **project-review** — Orchestrates the review phase with review agents
4. **project-compound** — Orchestrates the compound phase for capturing learnings

Each skill should:
- Reference the project's specific agents by role name
- Follow the skill template from [plugin-structure.md](./references/plugin-structure.md)
- Include project-specific context and conventions
- Use `disable-model-invocation: true` (they have side effects)

### Step 8: Save Roster & Summarize

1. Save the final roster to `docs/rosters/{project-slug}-roster.md`
2. Present a summary of everything created:

```
Flow created successfully!

Output: [standalone plugin / in-project] at [path]

Created:
- [N] agent files
- [N] skill files
- 1 CLAUDE.md
- 1 roster document

Agents:
| Name | Category | File |
|------|----------|------|
| ... | ... | ... |

Next steps:
- For standalone: Install with `claude /plugin install [path]`
- For in-project: Flow is ready to use immediately
- Try: /project-plan [describe a feature]
- Add more agents: /fb:add-agent [description]
```

## Success Criteria

- [ ] Project description captured
- [ ] Output format chosen and target path set
- [ ] Interactive brainstorm completed with flow architect
- [ ] Roster approved by user
- [ ] Folder structure created without conflicts
- [ ] All agent files generated with valid format
- [ ] CLAUDE.md generated with workflow wiring
- [ ] Four phase skills generated
- [ ] Roster saved to docs/rosters/
- [ ] Summary presented with next steps
