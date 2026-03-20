---
name: fb:approve
description: Run the full evaluation pipeline (static review + dry-run test + approval) on generated agents. Use as the final quality gate before committing agents to a flow.
argument-hint: "[agent-name or 'all']"
disable-model-invocation: true
---

# Flow Builder: Approve Agents

Run the complete three-gate evaluation pipeline on one or all agents:
1. Static review (format, content, consistency)
2. Dry-run simulation (test with sample tasks)
3. Human approval (final gate)

This is the recommended way to evaluate agents — it combines `/fb:review-agent` and `/fb:test-agent` into a single workflow with a final approval step.

## Target

<target> $ARGUMENTS </target>

**If no target specified:** Default to "all" — evaluate every agent in the flow.

## Workflow

### Step 1: Locate Agents and Roster

Find the project flow's agents and roster:

1. Look for roster files in `docs/rosters/*-roster.md`
2. Look for agent files in `agents/` (standalone plugin) or `.claude/agents/` (in-project)
3. If no agents found, inform the user: "No agents found. Use `/fb:init` to create a flow first."

Read the roster for project context.

### Step 2: Gate 1 — Static Review

Run the agent-reviewer's analysis on all target agents:

1. Check format compliance, content quality, best practices
2. If reviewing "all", also check cross-agent consistency

**If any P1 (critical) issues found:**

Use `AskUserQuestion`:
- header: `"P1 Issues"`
- question: `"Found [N] critical issues across [M] agents. Fix before proceeding?"`
- options:
  - `Auto-fix and continue` — Regenerate affected agents with fixes, then re-review
  - `Show details` — Display findings, then return to this choice
  - `Proceed anyway` — Skip fixes, continue to Gate 2
  - `Abort` — Stop the evaluation

If auto-fix selected: spawn agent-generator with fix instructions, re-run review, confirm fixes resolved.

### Step 3: Gate 2 — Dry-Run Simulation

For each agent that passed (or was accepted in) Gate 1:

1. Generate a domain-specific sample task
2. Simulate the agent's response
3. Evaluate against 5 criteria

Present a summary of all dry-run results:

```
Dry-Run Results:

| Agent | Static Review | Dry-Run | Overall |
|-------|--------------|---------|---------|
| [name] | PASS/NEEDS WORK | PASS/NEEDS WORK | PASS/NEEDS WORK |
```

### Step 4: Gate 3 — Human Approval

Present the combined results using `AskUserQuestion`:

- header: `"Approve"`
- question: `"Evaluation complete. [N] passed, [M] need work. How would you like to proceed?"`
- options:
  - `Approve all passing` — Approve agents that passed both gates. Flag others for rework.
  - `Approve with fixes` — Auto-fix remaining issues on NEEDS WORK agents, then approve all
  - `Review individually` — Go through each agent one by one with approve/reject per agent
  - `Reject all` — Do not approve any agents, return to editing

**If "Review individually":** For each agent, use `AskUserQuestion`:
- header: `"[agent-name]"`
- question: `"[agent-name]: Static=[STATUS], Dry-run=[STATUS]. Approve?"`
- options: `Approve` / `Regenerate` / `Reject`

### Step 5: Save Evaluation Reports

For each evaluated agent, save a combined evaluation report:

1. Create `docs/evaluations/` directory if it doesn't exist
2. Write `docs/evaluations/[agent-name]-eval.md` using the evaluation report template
3. Include both the static review and dry-run results
4. Record the approval status and date

### Step 6: Summary

Display final results:

```
Evaluation Complete!

| Agent | Static | Dry-Run | Approved |
|-------|--------|---------|----------|
| [name] | PASS | PASS | Yes/No |

Reports saved to: docs/evaluations/

Approved: [N] / [Total]
[Next steps based on context — e.g., "Proceed with /fb:init Step 6" or "Agents ready to use"]
```

## Success Criteria

- [ ] Three-gate pipeline runs in order: static review → dry-run → human approval
- [ ] P1 issues surfaced and fixable before proceeding
- [ ] Every interaction uses AskUserQuestion with clickable options
- [ ] Evaluation reports saved to docs/evaluations/
- [ ] No agent approved without explicit user action
