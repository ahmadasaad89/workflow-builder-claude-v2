---
name: fb:compound
description: Run the full compound loop — evaluate the last work cycle, document lessons learned, and apply improvements to agent instructions. Use after completing a plan-work-review cycle.
argument-hint: "[optional context about the work cycle]"
disable-model-invocation: true
---

# Flow Builder: Compound

Run the full self-improvement loop for a generated flow. This is the compound step of the plan-work-review-compound cycle: it evaluates agent performance, documents lessons learned, and applies approved improvements to make the flow better for the next cycle.

## Work Cycle Context

<cycle_context> $ARGUMENTS </cycle_context>

**If the context is empty, the evaluator will examine the most recent work cycle from git history.**

## Workflow

### Step 1: Detect the Flow

Search for the project's roster document and flow structure:

1. Look for roster files in `docs/rosters/*-roster.md`
2. If no roster found, check for agents in `.claude/agents/` or `agents/`
3. If no flow is detected, inform the user: "No existing flow found. Use `/fb:init` to create one first."

Read the roster to understand the agent lineup, project context, and workflow assignments.

### Step 2: Evaluate (Phase 1)

Spawn the **flow-evaluator** agent to assess the last work cycle.

Pass:
- The work cycle context (from arguments or git history)
- The roster document
- Evidence from git history, evaluation reports, and agent files

The flow evaluator produces:
- Agent performance assessments
- P1/P2/P3 findings with evidence
- Concrete improvement proposals

### Step 3: Document Lessons (Phase 2)

While presenting evaluation results, run the **lessons-documenter** agent in parallel to capture patterns.

Pass:
- The evaluator's P1 and P2 findings
- The roster document (for project context)
- The existing docs/solutions/ directory (for deduplication)

The lessons documenter produces:
- Lesson documents in `docs/solutions/[category]/`
- Updates to existing lessons if applicable
- Recommendations for CLAUDE.md Patterns section updates

### Step 4: Present and Approve (Phase 3)

Use `AskUserQuestion` to present the combined results:

- header: `"Compound"`
- question: `"Evaluation: [N] improvements ([X] P1, [Y] P2). Lessons: [M] to document. What next?"`
- options:
  - `Apply all improvements` — Apply all P1 + P2 proposals and save all lessons
  - `Apply P1 only` — Apply only critical improvements, save all lessons
  - `Review individually` — Go through each proposal and lesson one by one
  - `Document only` — Save lessons but don't modify agent files

If "Review individually" is selected, present each item using `AskUserQuestion`:
- header: `"Change"`
- question: `"[Description of change or lesson]. Approve?"`
- options: `Apply` / `Skip` / `Modify`

### Step 5: Apply Changes (Phase 4)

If improvements were approved:

1. Spawn the **instruction-updater** agent with approved proposals
2. The instruction-updater applies changes and records before/after snapshots
3. Note that the agent-reviewer should be run on modified agent files

### Step 6: Save Everything (Phase 5)

Save all outputs:

1. **Improvement report** — Write to `docs/evaluations/improvement-[date].md` using the improvement report template
2. **Lesson documents** — Already written by the lessons-documenter in Step 3
3. **Updated files** — Already modified by the instruction-updater in Step 5

### Step 7: Summary

Show the user the complete compound loop results:

```
Compound loop complete for: [flow name]

Evaluation:
- Agents evaluated: [count]
- Findings: [X] P1, [Y] P2, [Z] P3

Improvements:
- Proposed: [count]
- Applied: [count]
- Files modified: [list]

Lessons:
- New lessons documented: [count]
- Existing lessons updated: [count]
- CLAUDE.md patterns added: [count]

Reports saved:
- docs/evaluations/improvement-[date].md
- docs/solutions/[category]/[lesson-files]

The flow is now updated for the next cycle.
```

## Success Criteria

- [ ] Flow detected and roster read
- [ ] Flow evaluator assessed the work cycle
- [ ] Lessons documenter captured patterns
- [ ] Results presented with clickable options via AskUserQuestion
- [ ] Approved changes applied with before/after tracking
- [ ] Improvement report saved
- [ ] Lesson documents saved
- [ ] Summary presented to user
