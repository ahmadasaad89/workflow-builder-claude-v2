---
name: fb:test-agent
description: Run dry-run simulation testing on generated agents with sample tasks. Use to verify agents produce useful output before committing them to a flow.
argument-hint: "[agent-name or 'all']"
disable-model-invocation: true
---

# Flow Builder: Test Agent

Test one or all agents by simulating them with realistic, domain-specific sample tasks. Evaluates whether the agent produces useful, well-structured output that follows its defined format.

## Target

<target> $ARGUMENTS </target>

**If no target specified:** Default to "all" — test every agent in the flow.

## Workflow

### Step 1: Locate Agents and Roster

Find the project flow's agents and roster:

1. Look for roster files in `docs/rosters/*-roster.md`
2. Look for agent files in `agents/` (standalone plugin) or `.claude/agents/` (in-project)
3. If no agents found, inform the user: "No agents found. Use `/fb:init` to create a flow first."

Read the roster for project context — the dry-run simulator needs the domain, stack, and target users to generate realistic sample tasks.

### Step 2: Determine Test Scope

- If a specific agent name was provided: test only that agent
- If "all" or no argument: test every agent sequentially

### Step 3: Run Dry-Run Simulation

For each agent in scope:

1. Read the agent file to understand its role, output format, and quality standards
2. Generate a realistic sample task grounded in the project domain
3. Simulate the agent — adopt its role and produce output following its instructions
4. Self-evaluate the output against 5 criteria:
   - Follows output format
   - Addresses task requirements
   - Uses domain terminology
   - Stays in scope
   - Output is useful

### Step 4: Present Results Per Agent

After each agent's dry-run, use `AskUserQuestion` to present the result:

- header: `"[agent-name]"`
- question: `"[agent-name]: [VERDICT]. [1-line summary]. What would you like to do?"`
- options:
  - `Approve` — Agent passes, move to next
  - `Regenerate` — Rewrite the agent with specific improvement feedback
  - `Edit manually` — Open the agent file for manual editing
  - `Skip` — Move to next without approving

### Step 5: Handle Selected Action

- **Approve**: Mark as passed, move to next agent.
- **Regenerate**: Spawn the agent-generator with the dry-run feedback as improvement instructions. After regeneration, re-run the dry-run on the new version.
- **Edit manually**: Run `open [agent-file-path]` to open in the user's editor. When they return, re-run the dry-run.
- **Skip**: Move to next agent without approval.

### Step 6: Summary

After all agents are tested, display:

```
Dry-Run Results: [N] agents tested

| Agent | Verdict | Task Used |
|-------|---------|-----------|
| [name] | PASS/NEEDS WORK/FAIL | "[brief task description]" |

Passed: [N] / [Total]
```

## Success Criteria

- [ ] Each tested agent gets a domain-specific sample task (not generic)
- [ ] Simulated output follows the agent's defined format
- [ ] 5-criterion evaluation completed for each agent
- [ ] User presented with approve/regenerate/edit/skip options via AskUserQuestion
- [ ] Summary shows overall results
