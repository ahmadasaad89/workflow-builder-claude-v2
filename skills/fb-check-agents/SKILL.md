---
name: fb:check-agents
description: Check agent quality with static review, dry-run simulation, and approval. Use to verify agents are well-structured and produce useful output before committing them to a flow.
argument-hint: "[agent-name or 'all']"
disable-model-invocation: true
---

# Flow Builder: Check Agents

Run a quality check on one or all agents in a project flow. Performs static review (format, content, consistency), dry-run simulation (test with sample tasks), and presents results for approval.

## Target

<target> $ARGUMENTS </target>

**If no target specified:** Default to "all" — check every agent in the flow.

## Workflow

### Step 1: Locate Agents and Roster

Find the project flow's agents and roster:

1. Look for roster files in `docs/rosters/*-roster.md`
2. Look for agent files in `agents/` (standalone plugin) or `.claude/agents/` (in-project)
3. If no agents found, inform the user: "No agents found. Use `/fb:init` to create a flow first."

Read the roster for project context (domain, stack, target users).

### Step 2: Static Review

Run the agent-reviewer's analysis on all target agents:

1. **Format compliance** — Check YAML frontmatter, examples block, required sections
2. **Content quality** — Check domain specificity, actionable responsibilities, defined output format
3. **Best practice adherence** — Check imperative instructions, specific examples, reasonable scope
4. If checking "all", also perform **cross-agent consistency** checks:
   - Responsibility overlaps between agents
   - Bidirectional interaction references
   - Referenced agents exist in the roster
   - Consistent domain terminology
   - Complete workflow phase coverage

**If any P1 (critical) issues found:**

Use `AskUserQuestion`:
- header: `"P1 Issues"`
- question: `"Found [N] critical issues across [M] agents. Fix before proceeding?"`
- options:
  - `Auto-fix and continue` — Regenerate affected agents with fixes, then re-review
  - `Show details` — Display findings, then return to this choice
  - `Proceed anyway` — Skip fixes, continue to dry-run
  - `Abort` — Stop the check

If auto-fix selected: spawn agent-generator with fix instructions, re-run review, confirm fixes resolved.

### Step 3: Dry-Run Simulation

For each agent that passed (or was accepted in) the static review:

1. Read the agent file to understand its role, output format, and quality standards
2. Generate a realistic sample task grounded in the project domain
3. Simulate the agent — adopt its role and produce output following its instructions
4. Evaluate the output against 5 criteria:
   - Follows output format
   - Addresses task requirements
   - Uses domain terminology
   - Stays in scope
   - Output is useful

### Step 4: Results and Approval

Present the combined results using `AskUserQuestion`:

- header: `"Results"`
- question: `"Check complete. [N] passed, [M] need work. How to proceed?"`
- options:
  - `Approve all passing` — Approve agents that passed both checks
  - `Approve with fixes` — Auto-fix remaining issues, then approve all
  - `Review individually` — Go through each agent one by one
  - `Reject all` — Do not approve any agents

**If "Review individually":** For each agent, use `AskUserQuestion`:
- header: `"[agent-name]"`
- question: `"[agent-name]: Static=[STATUS], Dry-run=[STATUS]. Approve?"`
- options: `Approve` / `Regenerate` / `Reject`

### Step 5: Save Evaluation Reports

For each checked agent, save a combined evaluation report:

1. Create `docs/evaluations/` directory if it doesn't exist
2. Write `docs/evaluations/[agent-name]-eval.md` using the evaluation report template
3. Include both the static review and dry-run results
4. Record the approval status and date

### Step 6: Summary

```
Check complete!

| Agent | Static | Dry-Run | Approved |
|-------|--------|---------|----------|
| [name] | PASS | PASS | Yes/No |

Reports saved to: docs/evaluations/

Approved: [N] / [Total]
```

## Success Criteria

- [ ] Static review + dry-run simulation run in order
- [ ] P1 issues surfaced and fixable before proceeding
- [ ] Every interaction uses AskUserQuestion with clickable options
- [ ] Evaluation reports saved to docs/evaluations/
- [ ] No agent approved without explicit user action
