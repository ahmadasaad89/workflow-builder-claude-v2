---
name: fb:evaluate
description: Evaluate a generated flow's performance and propose improvements to agent instructions. Use after work cycles to identify what's working and what needs updating.
argument-hint: "[agent-name or 'all' or 'last-cycle']"
disable-model-invocation: true
---

# Flow Builder: Evaluate

Evaluate a generated flow's performance after work cycles. Analyzes agent outputs, user corrections, and workflow patterns to propose concrete improvements to agent instructions, CLAUDE.md, and skill parameters.

## Evaluation Scope

<evaluation_scope> $ARGUMENTS </evaluation_scope>

**If the scope is empty, default to evaluating the last work cycle.**

## Workflow

### Step 1: Detect the Flow

Search for the project's roster document and flow structure:

1. Look for roster files in `docs/rosters/*-roster.md`
2. If no roster found, check for agents in `.claude/agents/` or `agents/`
3. If no flow is detected, inform the user: "No existing flow found. Use `/fb:init` to create one first."

Read the roster to understand the agent lineup, project context, and workflow assignments.

### Step 2: Determine Scope

Parse the evaluation scope argument:

- **Agent name** (e.g., "czech-language-expert"): Evaluate that specific agent's recent performance
- **"all"**: Evaluate all agents in the flow
- **"last-cycle"** or empty: Evaluate the most recent plan-work-review cycle

### Step 3: Gather Evidence

Collect work cycle data:

1. **Git history** — Read recent commits and diffs relevant to the scope
2. **Evaluation reports** — Check `docs/evaluations/` for existing reports
3. **Lessons documented** — Check `docs/solutions/` for previously captured patterns
4. **Agent files** — Read the agent instruction files being evaluated

### Step 4: Run the Flow Evaluator

Spawn the **flow-evaluator** agent with the gathered evidence.

Pass:
- The scope (which agents to evaluate)
- The roster document (for project context)
- The gathered evidence (git history summary, evaluation reports, agent files)

The flow evaluator produces a structured evaluation with P1/P2/P3 findings and improvement proposals.

### Step 5: Present Findings

Use `AskUserQuestion` to present the evaluation results:

- header: `"Evaluation"`
- question: `"Found [N] improvements ([X] P1, [Y] P2). How to proceed?"`
- options:
  - `Apply P1 changes` — Auto-apply critical improvements
  - `Review each proposal` — Go through proposals one by one
  - `Show full report` — Display the complete evaluation report
  - `Skip` — No changes, just save the report

### Step 6: Apply Changes (If Approved)

If the user chose to apply changes:

1. Spawn the **instruction-updater** agent with the approved proposals
2. The instruction-updater applies changes and records before/after snapshots
3. After changes are applied, note that the agent-reviewer should be run on modified files

If "Review each proposal" was selected, present each proposal individually using `AskUserQuestion`:
- header: `"Proposal"`
- question: `"[Change description]. Apply this change?"`
- options: `Apply` / `Skip` / `Modify` / `Cancel remaining`

### Step 7: Save Report

Write the evaluation results to `docs/evaluations/improvement-[date].md` using the improvement report template.

Include:
- Full evaluation output from the flow evaluator
- Which proposals were approved/rejected
- Changes applied (with before/after snapshots if any)

### Step 8: Summary

Show the user what was evaluated and what happened:

```
Evaluation complete for: [scope]

Agents evaluated: [count]
Findings: [X] P1, [Y] P2, [Z] P3
Changes applied: [count]

Report saved: docs/evaluations/improvement-[date].md

Next steps:
- Run /fb:compound to also document lessons and update patterns
- Run /fb:review-agent on modified agents to verify quality
```

## Success Criteria

- [ ] Flow detected and roster read
- [ ] Evidence gathered from git history and existing reports
- [ ] Flow evaluator produced structured findings
- [ ] Findings presented with clickable options via AskUserQuestion
- [ ] Approved changes applied with before/after tracking
- [ ] Report saved to docs/evaluations/
- [ ] Summary presented to user
