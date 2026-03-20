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

IMPORTANT: This is a conversation with the user, NOT a single-shot generation. Every question MUST use the `AskUserQuestion` tool to create a clickable popup with selectable options.

Run the brainstorm directly (do NOT spawn as a background subagent — this requires live user interaction):

**Ask these questions in order, one at a time. Each uses AskUserQuestion with `header`, `question`, `options` (2-4 with label + description), and `multiSelect`.**

1. **Domain** — Call `AskUserQuestion` with header `"Domain"`, question about project domain, 3 options derived from the project description. Wait for answer.
2. **Goal** — Call `AskUserQuestion` with header `"Goal"`, question about primary goal, 3 options based on domain answer. Wait for answer.
3. **Users** — Call `AskUserQuestion` with header `"Users"`, question about target users, 3 options based on domain + goal. Wait for answer.
4. **Stack** — Call `AskUserQuestion` with header `"Stack"`, question about technical stack, 3 appropriate options. Wait for answer.
5. **Needs** — Call `AskUserQuestion` with header `"Needs"`, multiSelect: true, 3-4 domain-specific concerns. Wait for answer.
6. **Team size** — Call `AskUserQuestion` with header `"Team size"`, options: Lean (3-4) / Standard (5-7) / Comprehensive (8+). Wait for answer.

After all 6 answers are collected, design the agent roster and present it as a summary table. Then call `AskUserQuestion` with header `"Roster"` to ask for approval before proceeding.

Do NOT skip questions. Do NOT print questions as plain text — always use the AskUserQuestion tool.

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

### Step 5.5: Evaluate Generated Agents

Run the three-gate evaluation pipeline on all generated agents before proceeding.

1. **Static review** — Run the agent-reviewer on all agents: check format compliance, content quality, cross-agent consistency, and best practices
2. **Present P1/P2 issues** — If any critical (P1) or important (P2) issues found, use `AskUserQuestion`:
   - header: `"Review"`
   - question: `"Agent review found [N] issues. How to proceed?"`
   - options: `Auto-fix and continue` / `Show details` / `Accept as-is`
3. **Dry-run simulation** — For each agent, generate a domain-specific sample task, simulate the agent's response, and evaluate the output quality
4. **Present results and approve** — Use `AskUserQuestion`:
   - header: `"Approve"`
   - question: `"[N] agents passed, [M] need work. Approve?"`
   - options: `Approve all passing` / `Approve with fixes` / `Review individually` / `Reject`
5. **Save evaluation reports** — Write results to `docs/evaluations/[agent-name]-eval.md`

Only proceed to Step 6 after the user has approved the agents. No agent should be wired into the workflow without passing through this gate.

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

1. **project-plan** — Orchestrates the plan phase with the roster's planning agents. Must include:
   - A "Step 0: Review Prior Learnings" that reads CLAUDE.md Patterns and checks docs/solutions/ before planning
   - A "Conflict Resolution" section: domain expert wins on domain questions, process/UX agent wins on interaction design and workflow
2. **project-work** — Orchestrates the work phase with development agents
3. **project-review** — Orchestrates the review phase with review agents
4. **project-compound** — Captures project knowledge AND improves agent instructions

Each skill should:
- Reference the project's specific agents by role name
- Follow the skill template from [plugin-structure.md](./references/plugin-structure.md)
- Include project-specific context and conventions
- Use `disable-model-invocation: true` (they have side effects)

**For project-compound specifically:** Follow the patterns in [compound-skill-patterns.md](./references/compound-skill-patterns.md). The generated compound skill must be self-contained — it does not depend on the Flow Builder plugin being installed. It handles two phases: (1) capture project domain knowledge (automatic), (2) evaluate and improve agent instructions (requires human approval via AskUserQuestion).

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
