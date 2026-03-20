---
name: fb:review-agent
description: Run static quality analysis on generated agent files. Use to check agent format, content quality, and cross-agent consistency before committing agents to a flow.
argument-hint: "[agent-name or 'all']"
disable-model-invocation: true
---

# Flow Builder: Review Agent

Run static quality analysis on one or all agents in a project flow. Checks format compliance, content quality, cross-agent consistency, and best practice adherence. Produces prioritized findings (P1/P2/P3).

## Target

<target> $ARGUMENTS </target>

**If no target specified:** Default to "all" — review every agent in the flow.

## Workflow

### Step 1: Locate Agents and Roster

Find the project flow's agents and roster:

1. Look for roster files in `docs/rosters/*-roster.md`
2. Look for agent files in `agents/` (standalone plugin) or `.claude/agents/` (in-project)
3. If no agents found, inform the user: "No agents found. Use `/fb:init` to create a flow first."

Read the roster for project context (domain, stack, target users) and the full agent list.

### Step 2: Determine Review Scope

- If a specific agent name was provided: review only that agent
- If "all" or no argument: review every agent in the flow

### Step 3: Run Static Review

For each agent in scope, perform the agent-reviewer's analysis:

1. **Format compliance** — Check YAML frontmatter, examples block, required sections
2. **Content quality** — Check domain specificity, actionable responsibilities, defined output format
3. **Best practice adherence** — Check imperative instructions, specific examples, reasonable scope

If reviewing "all", also perform **cross-agent consistency** checks:
- Responsibility overlaps between agents
- Bidirectional interaction references
- Referenced agents exist in the roster
- Consistent domain terminology
- Complete workflow phase coverage

### Step 4: Present Findings

Display a summary of findings:

```
Review Results: [N] agents reviewed

| Agent | Status | P1 | P2 | P3 |
|-------|--------|----|----|-----|
| [name] | PASS/NEEDS WORK/FAIL | [count] | [count] | [count] |
```

If any issues found, use `AskUserQuestion` to ask:

- header: `"Action"`
- question: `"How would you like to handle the review findings?"`
- options:
  - `Fix P1 issues` — Regenerate agents with critical fixes applied
  - `Fix all issues` — Regenerate agents with all fixes applied
  - `Show details` — Display the full review report for each agent
  - `Accept as-is` — Skip fixes and proceed

### Step 5: Handle Selected Action

- **Fix P1/all issues**: For each agent with issues, spawn the agent-generator with specific fix instructions derived from the findings. Re-run review on the fixed agents.
- **Show details**: Print the full review report for each agent, then return to Step 4 options.
- **Accept as-is**: Done.

## Success Criteria

- [ ] All target agents reviewed with structured findings
- [ ] Findings prioritized as P1 (critical), P2 (important), P3 (minor)
- [ ] Cross-agent consistency checked when reviewing "all"
- [ ] User presented with actionable options via AskUserQuestion
