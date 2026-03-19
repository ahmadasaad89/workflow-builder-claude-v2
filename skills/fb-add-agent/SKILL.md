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

Use the platform's blocking question tool (AskUserQuestion in Claude Code) to clarify the new agent:

1. **Category**: "What category is this agent?" (domain-expert / process / development / review)
2. **Responsibilities**: "What are its key responsibilities?" (if not clear from description)
3. **Interactions**: "Which existing agents should it work with?" (show current roster as options)
4. **Workflow phases**: "Which phases should this agent participate in?" (plan / work / review / compound — multi-select)

Skip questions that are already clear from the description.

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
