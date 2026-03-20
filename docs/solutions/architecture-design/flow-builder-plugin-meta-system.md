---
title: "Flow Builder Plugin — Meta-System for Generating Project-Specific AI Workflows"
date: 2026-03-20
category: architecture-design
tags:
  - claude-code
  - plugin
  - compound-engineering
  - workflow-generation
  - meta-system
  - agents
  - skills
---

# Flow Builder Plugin — Meta-System for Generating Project-Specific AI Workflows

## Problem

Building a project-specific compound engineering flow was manual — requiring deep knowledge of the Claude Code plugin structure, agent file conventions, skill authoring, and wiring everything into a coherent plan-work-review-compound loop. No systematic way existed to generate, evaluate, or iteratively improve a set of specialized agents tailored to a specific project domain. This limited compound engineering adoption to developers who had extensively studied the plugin system.

## Root Cause

The fundamental gap was the absence of a meta-layer: a system that could reason about what agents a project needs, generate them following strict conventions, verify their quality, and improve them over time. Each of these steps (discovery, generation, evaluation, improvement) was a separate manual effort with no automation or standardization.

## Solution

A Claude Code plugin (`flow-builder`) with 7 agents, 8 skills, and 6 templates, built in three independently useful phases.

### Phase 1: Core Scaffold

Two agents handle the core generation work:

- **flow-architect** — Runs an interactive brainstorm using AskUserQuestion popups (6 sequential questions: domain, goal, users, stack, needs, team size). Produces a structured roster document mapping agents to workflow phases.
- **agent-generator** — Consumes the roster and produces agent instruction files from templates, tailored by category (domain expert, process, development, review).

Three skills orchestrate the process:
- `/fb:init [description]` — Full flow creation from scratch
- `/fb:add-agent [description]` — Add a new agent to an existing flow
- `fb-scaffold` — Background knowledge for folder structures (not user-invocable)

### Phase 2: Evaluation Pipeline

Three-gate quality system before any agent is committed:

1. **agent-reviewer** (static analysis) — Checks format compliance, content quality, cross-agent consistency, best practices. Findings prioritized as P1/P2/P3.
2. **dry-run-simulator** (dynamic testing) — Generates domain-specific sample tasks, simulates the agent's response, evaluates against 5 criteria (format, requirements, terminology, scope, usefulness).
3. **Human approval** — via AskUserQuestion with approve/reject/edit options.

Skill: `/fb:check-agents` (consolidated from the original three separate commands)

### Phase 3: Self-Improvement Loop

Three agents close the compound engineering loop:

- **flow-evaluator** — Examines git history and work cycle artifacts. Applies signal filtering: 3+ occurrences = P1 (update now), 2 = P2 (track), 1 = P3 (note), trivial = noise.
- **instruction-updater** — Applies approved changes to agent files with before/after snapshots in improvement reports.
- **lessons-documenter** — Captures reusable patterns in `docs/solutions/` organized by category (agent-patterns, workflow-patterns, domain-patterns, anti-patterns).

Skills: `/fb:evaluate [agent or 'all']`, `/fb:compound [context]`

## Key Design Decisions

### Agent file convention
YAML frontmatter (`name`, `description`, `model: inherit`) + examples block (2-3 scenarios with context/user/assistant/commentary) + role description + responsibilities + output format + quality standards. Agents reference each other by role name ("Consult the Czech Language Expert"), never by file path. CLAUDE.md is the wiring layer.

### Dual output format
Standalone plugin (installable via `claude /plugin install <path>`) or in-project (files in `.claude/` directory). User chooses per project.

### Template system
All templates in `templates/` use `{{PLACEHOLDER}}` tokens with a Placeholder Guide table. Six templates cover: agent files, skill files, plugin.json, CLAUDE.md, evaluation reports, improvement reports.

### Naming conventions
Skills use `fb-` prefix in directories, `fb:` prefix in slash commands. Agent files use kebab-case. Template files use `.template.md` suffix.

### Self-contained generated flows
Generated flows are self-sustaining — they don't need the Flow Builder plugin installed to improve. The generated `/project-compound` skill handles both project knowledge capture and agent improvement in one command. The Flow Builder's role ends at generation time, like a compiler.

### Before/after tracking
The compound step records section snapshots in improvement reports before applying edits. Git history provides the complete change trail. No special diff mechanism needed.

## Investigation Steps

1. **Requirements brainstorm** — Documented as `docs/brainstorms/2026-03-19-flow-builder-requirements.md`. Key decisions: interactive brainstorm over templates, dual output format, three-gate evaluation, phased execution.
2. **Phase 1 planning and build** — Plan at `docs/plans/2026-03-19-001-feat-flow-builder-phase1-core-scaffold-plan.md`. Resolved deferred questions: minimal plugin.json, agent coupling by role name, in-project conflict handling.
3. **UX iteration** — Initial implementation printed questions as text. Required adding explicit AskUserQuestion enforcement with "CRITICAL" instructions and exact tool call format examples in every interactive file.
4. **Phase 2 planning and build** — Plan at `docs/plans/2026-03-20-001-feat-flow-builder-phase2-evaluation-pipeline-plan.md`. Resolved: sample tasks generated by dry-run simulator itself from roster context.
5. **Phase 3 planning and build** — Plan at `docs/plans/2026-03-20-002-feat-flow-builder-phase3-self-improvement-loop-plan.md`. Resolved: before/after diffs via report snapshots + git, signal filtering via occurrence thresholds.

## Prevention Strategies

### 1. Enforce tool usage in interactive agents
Every agent and skill that asks a question must contain the exact tool call syntax as a code block example. Use "CRITICAL" and "MUST" language. Add both positive ("MUST use AskUserQuestion") and negative ("NEVER print questions as text") constraints. Test in-context, not just standalone.

### 2. Establish coupling conventions before writing any agent
The "role name, not file path" convention must be a day-zero architectural decision. Designate a single wiring layer (CLAUDE.md) and enforce the convention in generation templates mechanically.

### 3. Define signal thresholds before building improvement loops
Without explicit thresholds, the default behavior is over-updating. Set occurrence-based priority tiers (P1/P2/P3/noise) and separate observation from action with a review gate.

### 4. Standardize templates with placeholder guides
Every template needs a Placeholder Guide table listing each token, whether it's required, and an example value. A Rules section states constraints. Validate after rendering by grepping for unreplaced `{{` tokens.

### 5. Treat CLAUDE.md as load-bearing infrastructure
It's the central instruction file read at session start. Changes require the same rigor as code changes. Conventions not in CLAUDE.md don't exist as far as agents are concerned.

## Related Documents

- **Origin:** [docs/brainstorms/2026-03-19-flow-builder-requirements.md](../../brainstorms/2026-03-19-flow-builder-requirements.md)
- **Phase 1 plan:** [docs/plans/2026-03-19-001-feat-flow-builder-phase1-core-scaffold-plan.md](../../plans/2026-03-19-001-feat-flow-builder-phase1-core-scaffold-plan.md)
- **Phase 2 plan:** [docs/plans/2026-03-20-001-feat-flow-builder-phase2-evaluation-pipeline-plan.md](../../plans/2026-03-20-001-feat-flow-builder-phase2-evaluation-pipeline-plan.md)
- **Phase 3 plan:** [docs/plans/2026-03-20-002-feat-flow-builder-phase3-self-improvement-loop-plan.md](../../plans/2026-03-20-002-feat-flow-builder-phase3-self-improvement-loop-plan.md)
