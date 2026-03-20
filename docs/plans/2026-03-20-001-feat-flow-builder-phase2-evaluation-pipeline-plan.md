---
title: "feat: Flow Builder Phase 2 - Evaluation Pipeline"
type: feat
status: completed
date: 2026-03-20
origin: docs/brainstorms/2026-03-19-flow-builder-requirements.md
---

# Flow Builder Phase 2: Evaluation Pipeline

## Overview

Add a three-gate evaluation pipeline to the Flow Builder so that every generated agent, skill, or command is quality-checked before being committed to a flow. The pipeline consists of: (1) an agent-reviewer that performs static analysis of agent instruction files, (2) a dry-run simulator that tests agents with representative sample tasks, and (3) a human approval gate with a clear approve/reject workflow. This implements requirements R5, R6, and R7 from the origin document.

(see origin: `docs/brainstorms/2026-03-19-flow-builder-requirements.md` — three-gate evaluation decision)

## Problem Statement / Motivation

Phase 1 generates agents but has no way to check if they're any good. A generated agent might have invalid frontmatter, vague instructions, conflicting responsibilities with other agents, or simply produce bad output when given a real task. Without evaluation, the user is the only quality gate — and they may not know what a good agent file looks like.

The evaluation pipeline catches problems before the user needs to, and builds confidence that generated flows actually work.

## Proposed Solution

Add to the flow-builder plugin:
- **2 new agents**: agent-reviewer (static analysis), dry-run-simulator (dynamic testing)
- **3 new skills**: fb:review-agent, fb:test-agent, fb:approve
- **1 new template**: evaluation-report.template.md
- **Integration**: Wire the pipeline into fb:init and fb:add-agent so evaluation runs automatically

## Technical Approach

### New Files

```
workflow-builder-claude/
├── agents/
│   └── workflow/
│       ├── agent-reviewer.md          # NEW: Static quality analysis
│       └── dry-run-simulator.md       # NEW: Dynamic testing
├── skills/
│   ├── fb-review-agent/
│   │   └── SKILL.md                   # NEW: Review command
│   ├── fb-test-agent/
│   │   └── SKILL.md                   # NEW: Test command
│   └── fb-approve/
│       └── SKILL.md                   # NEW: Approval workflow
└── templates/
    └── evaluation-report.template.md  # NEW: Report format
```

### Implementation Units

#### Unit 1: Agent Reviewer Agent

**Goal:** Create a meta-agent that evaluates generated agent instruction files for quality.

**File:** `agents/workflow/agent-reviewer.md`

**What it checks (static analysis):**

1. **Format compliance**
   - Valid YAML frontmatter (name, description, model fields present)
   - `model: inherit` is set (not hardcoded)
   - Description includes both WHAT and WHEN
   - Examples block has 2-3 examples with context/user/assistant/commentary
   - Markdown structure follows the agent template

2. **Content quality**
   - Role description is specific to the project domain (not generic)
   - Responsibilities are actionable and non-overlapping with other agents
   - Output format is clearly defined
   - Quality standards are measurable

3. **Cross-agent consistency**
   - No responsibility overlaps between agents in the same roster
   - Cross-references use role names, not file paths
   - Interaction instructions are bidirectional (if A references B, B should know about A)
   - All agents referenced in interactions actually exist in the roster

4. **Best practice adherence**
   - Instructions are imperative, not vague
   - No "you should consider" — instead "check for X, flag if Y"
   - Domain terminology is consistent across agents
   - No placeholder text left unfilled

**Output format:**

```markdown
## Agent Review: [agent-name]

### Status: PASS | NEEDS WORK | FAIL

### Format Compliance
- [x] Valid YAML frontmatter
- [x] model: inherit set
- [ ] Description missing WHEN clause

### Content Quality
P1 - CRITICAL:
- [ ] Role description is generic — says "expert in the domain" without naming the actual domain

P2 - IMPORTANT:
- [ ] Responsibility 2 overlaps with [other-agent]'s responsibility 3

P3 - MINOR:
- [ ] Could add a third example for edge case scenarios

### Cross-Agent Consistency
- [x] All referenced agents exist
- [ ] [agent-a] references this agent but this agent doesn't reference [agent-a] back

### Summary
[N] issues found: [X] P1, [Y] P2, [Z] P3
Recommendation: [Fix P1 issues before proceeding / Ready with minor improvements / Approved]
```

**Patterns to follow:** Compound engineering review agents (`code-simplicity-reviewer.md`, `architecture-strategist.md`) — same structure of role description, systematic analysis steps, prioritized findings.

#### Unit 2: Dry-Run Simulator Agent

**Goal:** Create an agent that tests generated agents by giving them a sample task and evaluating the output.

**File:** `agents/workflow/dry-run-simulator.md`

**How it works:**

1. **Read the agent file** — Understand the agent's role, responsibilities, and expected output format
2. **Generate a sample task** — Create a realistic task that exercises the agent's core responsibilities, based on the project context from the roster
3. **Present the task and expected behavior** — Show the user what task will be used and what good output looks like
4. **Simulate the agent** — Adopt the agent's role and produce output as if the agent were handling the task
5. **Self-evaluate** — Assess whether the simulated output:
   - Follows the agent's defined output format
   - Addresses the task's requirements
   - Uses appropriate domain terminology
   - Stays within the agent's defined responsibilities
   - Would be useful to the user
6. **Report results** — Produce an evaluation report

**Resolving deferred question [R6]:** Sample tasks are generated by the dry-run simulator itself based on the agent's responsibilities and the project context from the roster. The simulator reads the roster's project context (domain, stack, users) and creates a task that a user would realistically give this agent. No generic task generator needed — the simulator tailors tasks per agent.

**Output format:**

```markdown
## Dry-Run Report: [agent-name]

### Sample Task
"[The task that was given to the agent]"

### Simulated Output
[The output the agent would produce]

### Evaluation

| Criterion | Result | Notes |
|-----------|--------|-------|
| Follows output format | PASS/FAIL | [detail] |
| Addresses task requirements | PASS/FAIL | [detail] |
| Uses domain terminology | PASS/FAIL | [detail] |
| Stays in scope | PASS/FAIL | [detail] |
| Output is useful | PASS/FAIL | [detail] |

### Verdict: PASS | NEEDS WORK | FAIL
[Summary and recommendations]
```

#### Unit 3: Evaluation Report Template

**Goal:** Provide a consistent format for evaluation reports.

**File:** `templates/evaluation-report.template.md`

Combines the agent-reviewer and dry-run outputs into a single report per agent:

```markdown
# Evaluation Report: {{AGENT_NAME}}

## Static Review
{{AGENT_REVIEW_OUTPUT}}

## Dry-Run Test
{{DRY_RUN_OUTPUT}}

## Overall Verdict: PASS | NEEDS WORK | FAIL

### Issues to Resolve
- [ ] [P1 issues from both reviews]
- [ ] [P2 issues from both reviews]

### Approved by: [pending / user name]
### Date: [date]
```

#### Unit 4: fb:review-agent Skill

**Goal:** Command to run static review on one or all agents in a flow.

**File:** `skills/fb-review-agent/SKILL.md`

**Workflow:**

```
/fb:review-agent [agent-name or "all"]
```

1. If agent name provided: read that agent file, run agent-reviewer
2. If "all" or no argument: find all agents in the flow, run agent-reviewer on each
3. For "all" mode: also run cross-agent consistency checks across the full roster
4. Present findings using `AskUserQuestion` with options:
   - **Fix P1 issues** — Auto-fix critical problems (regenerate agent with fixes)
   - **Fix all issues** — Auto-fix P1 + P2
   - **Show details** — Display full review report
   - **Skip** — Accept as-is

**Frontmatter:**
```yaml
name: fb:review-agent
description: Run static quality analysis on generated agent files. Use to check agent format, content quality, and cross-agent consistency.
argument-hint: "[agent-name or 'all']"
disable-model-invocation: true
```

#### Unit 5: fb:test-agent Skill

**Goal:** Command to run dry-run simulation on one or all agents.

**File:** `skills/fb-test-agent/SKILL.md`

**Workflow:**

```
/fb:test-agent [agent-name or "all"]
```

1. Read the roster for project context
2. If agent name provided: run dry-run simulator on that agent
3. If "all": run dry-run simulator on each agent sequentially
4. Present each result using `AskUserQuestion`:
   - **Approve** — Agent passes
   - **Regenerate** — Agent needs to be rewritten (spawn agent-generator with feedback)
   - **Edit instructions** — Open agent file for manual editing
   - **Skip** — Move to next agent

**Frontmatter:**
```yaml
name: fb:test-agent
description: Run dry-run simulation testing on generated agents with sample tasks. Use to verify agents produce useful output before committing them.
argument-hint: "[agent-name or 'all']"
disable-model-invocation: true
```

#### Unit 6: fb:approve Skill

**Goal:** Command to run the full evaluation pipeline (review + test + approve) as a single workflow.

**File:** `skills/fb-approve/SKILL.md`

**Workflow:**

```
/fb:approve [agent-name or "all"]
```

1. Run static review (agent-reviewer) on target agent(s)
2. If any P1 issues found: present them, offer to auto-fix before proceeding
3. Run dry-run simulation on target agent(s)
4. Combine results into an evaluation report
5. Present summary using `AskUserQuestion`:
   - **Approve all** — Mark all passing agents as approved
   - **Approve with fixes** — Auto-fix issues then approve
   - **Review individually** — Go through each agent one by one
   - **Reject** — Do not approve, return to editing
6. Save evaluation report to `docs/evaluations/[agent-name]-eval.md`

**Frontmatter:**
```yaml
name: fb:approve
description: Run the full evaluation pipeline (static review + dry-run test + approval) on generated agents. Use as the final gate before committing agents to a flow.
argument-hint: "[agent-name or 'all']"
disable-model-invocation: true
```

#### Unit 7: Integration with fb:init and fb:add-agent

**Goal:** Wire the evaluation pipeline into the existing flow creation commands.

**Files to modify:**
- `skills/fb-init/SKILL.md` — Add evaluation step after agent generation
- `skills/fb-add-agent/SKILL.md` — Add evaluation step after single agent generation

**Changes to fb:init:**

After Step 5 (Generate Agent Files), add:

```
### Step 5.5: Evaluate Generated Agents

Run the evaluation pipeline on all generated agents:

1. Run agent-reviewer on all agents (static analysis)
2. Present any P1/P2 issues — offer to auto-fix
3. Run dry-run simulation on each agent
4. Present results and ask for approval using AskUserQuestion

Only proceed to Step 6 (Generate CLAUDE.md) after the user approves the agents.
```

**Changes to fb:add-agent:**

After Step 3 (Generate Agent File), add:

```
### Step 3.5: Evaluate New Agent

Run the evaluation pipeline on the new agent:

1. Run agent-reviewer (including cross-agent consistency with existing agents)
2. Run dry-run simulation
3. Present results and ask for approval

Only proceed to Step 4 (Update Roster) after the user approves.
```

## Acceptance Criteria

### Functional Requirements

- [ ] `/fb:review-agent czech-language-expert` produces a structured review with P1/P2/P3 findings
- [ ] `/fb:review-agent all` reviews all agents and checks cross-agent consistency
- [ ] `/fb:test-agent czech-language-expert` generates a realistic sample task and evaluates the simulated output
- [ ] `/fb:test-agent all` tests all agents sequentially with progress tracking
- [ ] `/fb:approve all` runs the full pipeline (review + test + approve) as a single workflow
- [ ] All questions use `AskUserQuestion` with clickable options
- [ ] fb:init now includes evaluation step after agent generation
- [ ] fb:add-agent now includes evaluation step after agent generation
- [ ] Evaluation reports are saved to `docs/evaluations/`

### Quality Gates

- [ ] Agent reviewer catches invalid YAML frontmatter, missing description WHEN clause, responsibility overlaps
- [ ] Dry-run simulator generates domain-specific tasks (not generic)
- [ ] Both agents follow the compound engineering review agent pattern (role, systematic analysis, prioritized output)
- [ ] No agent is committed to a flow without passing through the approval gate

## Implementation Order

Execute in this order:

1. **Evaluation report template** (Unit 3) — Defines the output format
2. **Agent reviewer agent** (Unit 1) — Static analysis, can be tested immediately
3. **Dry-run simulator agent** (Unit 2) — Dynamic testing, can be tested immediately
4. **fb:review-agent skill** (Unit 4) — Wraps agent-reviewer
5. **fb:test-agent skill** (Unit 5) — Wraps dry-run simulator
6. **fb:approve skill** (Unit 6) — Combines both
7. **Integration** (Unit 7) — Wire into fb:init and fb:add-agent

## Deferred Questions (Resolved)

- **[R6] Sample tasks**: The dry-run simulator generates tasks itself based on the agent's responsibilities and project context. No separate task generator needed.

## Deferred to Phase 3

- Auto-evaluation after work cycles (R8)
- Instruction updating based on lessons learned (R9)
- On-demand evaluation command (R10)

## Sources & References

### Origin

- **Origin document:** [docs/brainstorms/2026-03-19-flow-builder-requirements.md](../brainstorms/2026-03-19-flow-builder-requirements.md) — Key decisions: three-gate evaluation (R5-R7), heuristic-based evaluation not formal verification, phased execution

### Internal References

- Phase 1 plan: `docs/plans/2026-03-19-001-feat-flow-builder-phase1-core-scaffold-plan.md`
- Agent template: `templates/agent.template.md` (defines what the reviewer checks against)
- Existing agents: `agents/workflow/flow-architect.md`, `agents/workflow/agent-generator.md`
- Compound engineering review agents: `~/.claude/plugins/cache/compound-engineering-plugin/compound-engineering/2.45.0/agents/review/` (pattern reference)
