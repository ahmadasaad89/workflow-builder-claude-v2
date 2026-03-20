---
name: fb:add-agent
description: Add a new specialized agent to an existing project flow. Use when you need a new role in your workflow, such as adding a database expert or security reviewer.
argument-hint: "[agent description]"
disable-model-invocation: true
---

# Flow Builder: Add Agent

Add a new specialized agent to an existing project flow. The new agent is generated, integrated into the roster and CLAUDE.md, and wired into the appropriate workflow phases.

## Agent Description

<agent_description> $ARGUMENTS </agent_description>

**If the agent description is empty, ask the user:** "What kind of agent would you like to add? Describe the role, expertise, or responsibility."

## Workflow

### Step 1: Detect Existing Flow

Search for the project's roster document and current flow structure:

1. Look for roster files in `docs/rosters/*-roster.md`
2. If no roster found, check for agents in `.claude/agents/` or `agents/`
3. If no flow is detected, inform the user: "No existing flow found. Use `/fb:init` to create one first."

Read the roster to understand:
- Current agent roster (names, categories, responsibilities)
- Project context (domain, stack, target users)
- Workflow assignments (which agents are in which phases)

Determine the output format:
- If `.claude-plugin/plugin.json` exists → standalone plugin
- If `.claude/agents/` exists → in-project

### Step 2: Clarify the New Role

Ask clarification questions using the `AskUserQuestion` tool — one at a time, with clickable options. Skip questions that are already clear from the description.

1. **Category** — Call `AskUserQuestion` with header `"Category"`, question: `"What category is this agent?"`, options:
   - `Domain expert` — Subject matter specialist for the project domain
   - `Process` — Manages workflow (PM, PO, QA roles)
   - `Development` — Handles implementation and coding
   - `Review` — Focuses on quality and correctness

2. **Interactions** — Call `AskUserQuestion` with header `"Works with"`, multiSelect: true, question: `"Which existing agents should it work with?"`, options derived from the current roster agent names.

3. **Workflow phases** — Call `AskUserQuestion` with header `"Phases"`, multiSelect: true, question: `"Which workflow phases should this agent participate in?"`, options:
   - `Plan` — Contributes to planning and requirements
   - `Work` — Participates during implementation
   - `Review` — Reviews output for quality
   - `Compound` — Captures learnings and updates

### Step 3: Generate Agent File

Spawn the **agent-generator** agent to create the new agent file.

Pass:
- The agent description and clarified details from Step 2
- The project context from the existing roster
- The target directory path
- The output format (standalone or in-project)

The agent-generator writes the file to:
- Standalone: `agents/{category}/{agent-name}.md`
- In-project: `.claude/agents/{agent-name}.md`

### Step 3.5: Evaluate New Agent

Run the evaluation pipeline on the new agent before adding it to the flow.

1. **Static review** — Run the agent-reviewer on the new agent, including cross-agent consistency checks against existing agents in the roster
2. **Dry-run simulation** — Generate a domain-specific sample task and test the agent
3. **Present results** — Use `AskUserQuestion`:
   - header: `"Evaluate"`
   - question: `"[agent-name]: Static=[STATUS], Dry-run=[STATUS]. Approve this agent?"`
   - options: `Approve` / `Regenerate with fixes` / `Edit manually` / `Cancel`
4. **Save evaluation report** — Write to `docs/evaluations/[agent-name]-eval.md`

Only proceed to Step 4 after the user approves the new agent.

### Step 4: Update Roster

Read the existing roster document and append the new agent entry:

```markdown
### [New Agent Name]
- **Category:** [category]
- **Description:** [description]
- **Responsibilities:**
  - [responsibility 1]
  - [responsibility 2]
- **Interacts with:** [other agents]
- **Output format:** [expected output]
- **Quality standards:**
  - [standard 1]
  - [standard 2]
```

Also update the Workflow Assignment section to include the new agent in the appropriate phases.

### Step 5: Update CLAUDE.md

Read the project's CLAUDE.md and update:

1. **Agent Roster table** — Add a row for the new agent
2. **Workflow section** — Add the agent to the appropriate phase descriptions
3. **Conventions** — Add any new conventions if the agent introduces new concerns

Do not modify any existing content beyond these additions.

### Step 6: Present for Approval

Show the user what was created and changed:

```
Agent added: [Agent Name]

New file: [path to agent file]

Updated:
- Roster: [path to roster] — added [agent name] entry
- CLAUDE.md — added to roster table and [phases] workflow sections

The [Agent Name] will:
- [Key responsibility 1]
- [Key responsibility 2]
- Participate in: [phases]
- Interact with: [other agents]
```

## Success Criteria

- [ ] Existing flow detected and roster read
- [ ] New agent role clarified
- [ ] Agent file generated with valid format
- [ ] Roster updated with new agent entry
- [ ] CLAUDE.md updated with new agent in roster and workflow
- [ ] Summary presented to user
