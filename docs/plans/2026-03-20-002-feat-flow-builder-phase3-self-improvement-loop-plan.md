---
title: "feat: Flow Builder Phase 3 - Self-Improvement Loop"
type: feat
status: completed
date: 2026-03-20
origin: docs/brainstorms/2026-03-19-flow-builder-requirements.md
---

# Flow Builder Phase 3: Self-Improvement Loop

## Overview

Add a self-improvement loop to the Flow Builder so that generated flows get better over time. After each plan-work-review cycle, an evaluation agent assesses what worked and what didn't, a lessons-learned documenter captures patterns worth keeping, and an instruction updater applies approved changes to agent files and CLAUDE.md. Users can also trigger evaluation on-demand. This implements requirements R8, R9, and R10 from the origin document.

(see origin: `docs/brainstorms/2026-03-19-flow-builder-requirements.md` — smart auto-compound, phased execution)

## Problem Statement / Motivation

Phases 1 and 2 generate and quality-check agents, but the generated flow is static after creation. If an agent's instructions produce poor results in practice, or if a useful pattern emerges during work, there's no mechanism to feed that back into the flow. The user must manually notice problems and edit agent files.

The self-improvement loop closes this gap: the flow observes its own performance and proposes concrete improvements, creating a compounding knowledge system where each work cycle makes the next one better.

(see origin: success criterion — "The self-improvement loop produces measurable improvements to agent instructions after 3+ work cycles")

## Proposed Solution

Add to the flow-builder plugin:
- **3 new agents**: flow-evaluator (assesses work cycles), instruction-updater (applies changes), lessons-documenter (captures patterns)
- **2 new skills**: fb:evaluate (on-demand evaluation), fb:compound (full compound loop)
- **1 new template**: improvement-report.template.md
- **Integration**: Wire fb:compound into generated flows' compound phase skills

## Technical Approach

### New Files

```
workflow-builder-claude/
├── agents/
│   └── workflow/
│       ├── flow-evaluator.md           # NEW: Assesses work cycles, proposes updates
│       ├── instruction-updater.md      # NEW: Applies approved changes to agent files
│       └── lessons-documenter.md       # NEW: Captures patterns in docs/solutions/
├── skills/
│   ├── fb-evaluate/
│   │   └── SKILL.md                    # NEW: On-demand evaluation
│   └── fb-compound/
│       └── SKILL.md                    # NEW: Full compound loop
└── templates/
    └── improvement-report.template.md  # NEW: Improvement tracking format
```

### Implementation Units

#### Unit 1: Flow Evaluator Agent

**Goal:** Create an agent that assesses completed work cycles in a generated flow and identifies what to improve.

**File:** `agents/workflow/flow-evaluator.md`

**How it works:**

1. **Read the work cycle context** — Examine recent git history (commits, diffs), completed plans, review feedback, and any evaluation reports from Phase 2
2. **Assess each agent's performance** — For each agent that participated in the work cycle:
   - Did the agent's output follow its defined format?
   - Was the output useful to the next step in the workflow?
   - Did the user need to significantly edit the agent's output?
   - Were there recurring corrections or patterns?
3. **Identify patterns** — Look for:
   - Recurring corrections the user makes to agent output
   - Domain terminology that agents consistently get wrong
   - Workflow bottlenecks (agents that slow things down)
   - Successful patterns worth codifying
   - Missing capabilities (user had to do something no agent covers)
4. **Filter signal from noise** — Apply a significance threshold:
   - P1 (Update now): Pattern observed 3+ times, or caused a workflow failure
   - P2 (Worth tracking): Pattern observed 2 times, or user explicitly corrected
   - P3 (Note): Single occurrence, may be one-off
   - Noise (Skip): Trivial style differences, one-time edge cases
5. **Propose improvements** — For each P1/P2 finding, produce a concrete proposal:
   - Which file to change (agent .md, CLAUDE.md, or skill)
   - What to change (specific text replacement or addition)
   - Why (evidence from the work cycle)
   - Expected impact

**Output format:**

```markdown
## Work Cycle Evaluation

### Cycle Summary
- Work cycle: [plan/feature reference]
- Agents involved: [list]
- Duration: [timeframe]

### Agent Performance

| Agent | Output Quality | Followed Format | User Corrections | Verdict |
|-------|---------------|-----------------|------------------|---------|
| [name] | Good/Mixed/Poor | Yes/Partial/No | [count] | [verdict] |

### Findings

#### P1 - Update Now
1. **[Finding title]**
   - Evidence: [what was observed, 3+ occurrences]
   - Affected: [agent/file]
   - Proposed change: [specific improvement]

#### P2 - Worth Tracking
1. **[Finding title]**
   - Evidence: [what was observed]
   - Affected: [agent/file]
   - Proposed change: [specific improvement]

#### P3 - Notes
- [observation]

### Improvement Proposals
| # | Target File | Change Type | Description | Priority |
|---|-------------|-------------|-------------|----------|
| 1 | [file] | [update/add/remove] | [what changes] | P1 |

### Summary
[N] improvements proposed: [X] P1, [Y] P2
Recommendation: [Apply P1 changes / Review individually / No changes needed]
```

**Patterns to follow:** Compound engineering review agents (prioritized findings, structured output). Also modeled after the ce:compound skill's Context Analyzer and Solution Extractor pattern.

#### Unit 2: Instruction Updater Agent

**Goal:** Apply approved improvements to agent files, CLAUDE.md, and skill parameters.

**File:** `agents/workflow/instruction-updater.md`

**How it works:**

1. **Read the improvement proposals** — From the flow evaluator's output
2. **For each approved proposal:**
   - Read the target file
   - Identify the specific section to modify
   - Generate the updated content
   - Apply the change using the Edit tool
3. **Track changes** — Record what was changed in the improvement report:
   - Before snapshot (the relevant section before the edit)
   - After snapshot (the relevant section after the edit)
   - Rationale (from the evaluator's proposal)
4. **Validate changes** — After applying:
   - Run the agent-reviewer on any modified agent files (Phase 2 integration)
   - Check that CLAUDE.md remains internally consistent
   - Verify no cross-references were broken

**Types of changes it can make:**

- **Agent instructions**: Add/update responsibilities, refine output format, add examples, adjust quality standards
- **CLAUDE.md Patterns section**: Add new patterns, update existing ones, remove outdated ones
- **CLAUDE.md Conventions section**: Add conventions discovered during work
- **Skill parameters**: Update skill descriptions or workflow steps based on what works

**What it will NOT do:**
- Delete agent files
- Change agent names or categories (would break references)
- Modify YAML frontmatter model settings
- Make changes without showing the user the before/after diff

**Resolving deferred question [R8-R9]:** Tracking before/after is handled by recording the relevant section snapshot before each edit in the improvement report. Additionally, since all files are git-tracked, `git diff` provides a complete history of changes over time. No special diff mechanism needed beyond the report snapshots and git history.

#### Unit 3: Lessons-Learned Documenter Agent

**Goal:** Capture useful patterns and anti-patterns from work cycles into `docs/solutions/` for future reference.

**File:** `agents/workflow/lessons-documenter.md`

**How it works:**

Modeled after compound engineering's ce:compound pattern (parallel subagent architecture for documentation).

1. **Read the evaluator's findings** — Especially P1 and P2 findings with evidence
2. **Classify each lesson** — Determine category:
   - `agent-patterns/` — Patterns for effective agent instructions
   - `workflow-patterns/` — Patterns for workflow organization
   - `domain-patterns/` — Domain-specific patterns discovered during work
   - `anti-patterns/` — Things that didn't work and why
3. **Check for existing lessons** — Search `docs/solutions/` for related documentation to avoid duplicates or contradictions
4. **Write the lesson document** — Follow a structured format:

```markdown
---
title: [Pattern Name]
category: [agent-patterns|workflow-patterns|domain-patterns|anti-patterns]
date: [date]
tags: [relevant tags]
source: [work cycle reference]
---

# [Pattern Name]

## Context
[When this pattern applies]

## Pattern
[What to do — specific and actionable]

## Evidence
[What work cycle demonstrated this]

## Anti-Pattern
[What NOT to do, if applicable]

## Related
- [Links to related lessons or agent files]
```

5. **Update the CLAUDE.md Patterns section** — If the lesson is significant enough, add a brief reference in the Patterns section of the project's CLAUDE.md

**Output:** Files in `docs/solutions/[category]/[slug].md`

#### Unit 4: Improvement Report Template

**Goal:** Provide a consistent format for tracking improvements over time.

**File:** `templates/improvement-report.template.md`

```markdown
# Improvement Report: {{CYCLE_REFERENCE}}

## Date: {{DATE}}
## Flow: {{FLOW_NAME}}

## Evaluation Summary
{{EVALUATOR_OUTPUT}}

## Changes Applied

### Agent Instruction Updates
| Agent | Section | Change | Before | After |
|-------|---------|--------|--------|-------|
{{AGENT_CHANGES}}

### CLAUDE.md Updates
| Section | Change | Detail |
|---------|--------|--------|
{{CLAUDE_MD_CHANGES}}

### Patterns Documented
| Lesson | Category | File |
|--------|----------|------|
{{LESSONS_DOCUMENTED}}

## Metrics
- Agents evaluated: {{AGENTS_EVALUATED}}
- Improvements proposed: {{IMPROVEMENTS_PROPOSED}}
- Improvements applied: {{IMPROVEMENTS_APPLIED}}
- Lessons documented: {{LESSONS_DOCUMENTED_COUNT}}

## Approved by: {{APPROVER}}
## Date: {{APPROVAL_DATE}}
```

#### Unit 5: fb:evaluate Skill

**Goal:** On-demand evaluation of a generated flow's performance (R10).

**File:** `skills/fb-evaluate/SKILL.md`

**Workflow:**

```
/fb:evaluate [agent-name or "all" or "last-cycle"]
```

1. **Detect the flow** — Find the roster and agent files (same detection as fb:add-agent)
2. **Determine scope:**
   - If agent name: evaluate that specific agent's recent performance
   - If "all": evaluate all agents in the flow
   - If "last-cycle" or no argument: evaluate the most recent work cycle
3. **Gather evidence** — Read recent git history, evaluation reports, and any docs/solutions/ entries
4. **Run the flow evaluator** — Spawn the flow-evaluator agent with the gathered evidence
5. **Present findings** — Use `AskUserQuestion`:
   - header: `"Evaluation"`
   - question: `"Found [N] improvements ([X] P1, [Y] P2). How to proceed?"`
   - options: `Apply P1 changes` / `Review each proposal` / `Show full report` / `Skip`
6. **If applying changes:** Spawn the instruction-updater agent with approved proposals
7. **Save report** — Write to `docs/evaluations/improvement-[date].md`

**Frontmatter:**
```yaml
name: fb:evaluate
description: Evaluate a generated flow's performance and propose improvements to agent instructions. Use after work cycles to identify what's working and what needs updating.
argument-hint: "[agent-name or 'all' or 'last-cycle']"
disable-model-invocation: true
```

#### Unit 6: fb:compound Skill

**Goal:** Full compound loop that runs evaluation, documents lessons, and applies improvements as a single workflow (R8 + R9).

**File:** `skills/fb-compound/SKILL.md`

**Workflow:**

```
/fb:compound [optional context about the work cycle]
```

1. **Detect the flow** — Find the roster and agent files
2. **Phase 1: Evaluate** — Run the flow evaluator on the last work cycle
3. **Phase 2: Document lessons** — Run the lessons-documenter on P1/P2 findings in parallel with presenting evaluation results
4. **Phase 3: Present and approve** — Use `AskUserQuestion`:
   - header: `"Compound"`
   - question: `"Evaluation complete. [N] improvements, [M] lessons to document. What next?"`
   - options: `Apply all improvements` / `Apply P1 only` / `Review individually` / `Document only (no changes)`
5. **Phase 4: Apply changes** — If approved, spawn the instruction-updater with approved proposals
6. **Phase 5: Save everything:**
   - Improvement report to `docs/evaluations/improvement-[date].md`
   - Lesson documents to `docs/solutions/[category]/`
   - Updated agent files and CLAUDE.md (if changes applied)
7. **Summary** — Show what was evaluated, documented, and updated

**Frontmatter:**
```yaml
name: fb:compound
description: Run the full compound loop — evaluate the last work cycle, document lessons learned, and apply improvements to agent instructions. Use after completing a plan-work-review cycle.
argument-hint: "[optional context about the work cycle]"
disable-model-invocation: true
```

#### Unit 7: Integration with Generated Flows

**Goal:** Wire the compound loop into flows generated by fb:init so it runs automatically.

**Files to modify:**
- `templates/claude-md.template.md` — Update the Compound Phase section
- `skills/fb-init/SKILL.md` — Generate compound phase skills that use fb:compound
- `skills/fb-init/references/claude-md-patterns.md` — Document the compound phase pattern

**Changes to claude-md.template.md:**

Update the Compound Phase section to include specific instructions:

```markdown
### Compound Phase
{{COMPOUND_PHASE_AGENTS}} capture learnings:
- The Flow Evaluator assesses what worked and what didn't in the last cycle
- The Lessons Documenter captures useful patterns in docs/solutions/
- The Instruction Updater applies approved improvements to agent files and CLAUDE.md
- Run `/project-compound` after each plan-work-review cycle
- Document patterns in docs/solutions/
```

**Changes to fb:init (Step 7: Generate Phase Skills):**

The generated `project-compound` skill should:
1. Reference the flow-evaluator, lessons-documenter, and instruction-updater agents
2. Follow the same evaluate → document → update → approve pattern as fb:compound
3. Include the project-specific context (roster, domain, agents) so evaluation is tailored

**Changes to claude-md-patterns.md:**

Add guidance for the Compound Phase:
- The compound phase should reference the three self-improvement agents
- Patterns section is explicitly marked as "grows over time through the compound step"
- Include instruction that the compound phase runs after each plan-work-review cycle

## Acceptance Criteria

### Functional Requirements

- [ ] `/fb:evaluate all` produces a structured evaluation with P1/P2/P3 findings per agent
- [ ] `/fb:evaluate [agent-name]` evaluates a single agent's recent performance
- [ ] `/fb:compound` runs the full loop: evaluate → document → update → approve
- [ ] Flow evaluator reads git history and previous evaluation reports for evidence
- [ ] Instruction updater shows before/after diffs for every proposed change
- [ ] Lessons documenter writes structured files to `docs/solutions/`
- [ ] All questions use `AskUserQuestion` with clickable options
- [ ] Improvement reports are saved to `docs/evaluations/`
- [ ] Generated flows (from fb:init) include compound phase skills that use the self-improvement agents
- [ ] Changes require human approval — no automatic updates without user consent

### Quality Gates

- [ ] Flow evaluator filters noise: single occurrences don't become P1 proposals
- [ ] Instruction updater validates changes by running agent-reviewer on modified files
- [ ] Lessons documenter checks for existing related docs before writing duplicates
- [ ] All three agents follow compound engineering patterns (role, systematic analysis, structured output)
- [ ] CLAUDE.md Patterns section grows over compound cycles (verifiable via git history)

## Implementation Order

Execute in this order:

1. **Improvement report template** (Unit 4) — Defines the output format
2. **Flow evaluator agent** (Unit 1) — Core assessment logic, can be tested standalone
3. **Lessons-learned documenter agent** (Unit 3) — Documentation, can be tested standalone
4. **Instruction updater agent** (Unit 2) — Change application, depends on evaluator output format
5. **fb:evaluate skill** (Unit 5) — Wraps flow evaluator
6. **fb:compound skill** (Unit 6) — Orchestrates the full loop
7. **Integration** (Unit 7) — Wire into generated flows

## Deferred Questions (Resolved)

- **[R8-R9] Tracking before/after diffs**: The instruction updater records section snapshots in the improvement report before applying edits. Git history provides the complete change trail. No special diff mechanism needed beyond report snapshots + git.
- **[R8] Signal vs noise filtering**: The flow evaluator uses occurrence-based thresholds — 3+ times = P1, 2 times = P2, 1 time = P3 note. User corrections count as strong signals. Single occurrences are noted but not proposed as changes.

## Sources & References

### Origin

- **Origin document:** [docs/brainstorms/2026-03-19-flow-builder-requirements.md](../brainstorms/2026-03-19-flow-builder-requirements.md) — Key decisions: smart auto-compound with signal filtering (R8), instruction updates with approval (R9), on-demand evaluation (R10)

### Internal References

- Phase 1 plan: `docs/plans/2026-03-19-001-feat-flow-builder-phase1-core-scaffold-plan.md`
- Phase 2 plan: `docs/plans/2026-03-20-001-feat-flow-builder-phase2-evaluation-pipeline-plan.md`
- CLAUDE.md template: `templates/claude-md.template.md` (Compound Phase section)
- CLAUDE.md patterns: `skills/fb-init/references/claude-md-patterns.md` (Patterns section guidance)
- Existing evaluation agents: `agents/workflow/agent-reviewer.md`, `agents/workflow/dry-run-simulator.md`
- Compound engineering ce:compound skill: `~/.claude/plugins/cache/compound-engineering-plugin/compound-engineering/2.45.0/skills/ce-compound/SKILL.md` (pattern reference for parallel subagent documentation)
