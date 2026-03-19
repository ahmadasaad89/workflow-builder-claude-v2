---
date: 2026-03-19
topic: flow-builder
---

# Flow Builder: A Meta-System for Building Project-Specific AI Workflows

## Problem Frame

Building a project-specific compound engineering flow today is manual: you need to know the plugin structure, write each agent/skill/command by hand, figure out which roles a project needs, and wire them into a working loop. There's no systematic way to generate, evaluate, or iteratively improve a set of specialized agents tailored to a specific project domain.

A developer with a project idea (e.g., a Czech language learning app) should be able to describe the project and get a complete, domain-specific workflow — with specialized agents (language expert, PM, UX designer, developers, QA, PO), wired into a plan-work-review-compound loop — generated, reviewed, and ready to use.

## Requirements

### Core System

- R1. Interactive brainstorm flow that discovers project needs through conversation, identifies required agent roles (domain experts + process roles), and builds an agent roster collaboratively with the user
- R2. Generate a complete folder structure for the project flow, outputting either as a standalone plugin (installable via Claude Code) or directly inside a target project repo (.claude/skills/, .claude/commands/, CLAUDE.md) — user chooses per project
- R3. Generate agent instruction files (.md) for each identified role, following compound engineering plugin conventions (YAML frontmatter, markdown body, proper structure)
- R4. Generate a CLAUDE.md for the target project that wires the agents into a coherent workflow with project-specific context, conventions, and patterns

### Evaluation Pipeline

- R5. Agent reviewer: a dedicated meta-agent that evaluates generated agent instructions for clarity, completeness, internal consistency, conflicts with other agents, and adherence to best practices (skill spec compliance, naming conventions, frontmatter)
- R6. Dry-run simulation: give each generated agent a representative sample task and evaluate whether its output is coherent and useful before committing it to the flow
- R7. Human approval gate: present the generated agent roster and instructions to the user for review before finalizing — no agent is added without explicit approval

### Self-Improvement Loop

- R8. After each plan-work-review cycle in the generated flow, an evaluation agent automatically assesses what worked and what didn't, deciding what's worth updating vs. noise
- R9. The evaluation agent can update agent instructions, CLAUDE.md patterns, and skill parameters based on lessons learned — making the flow better over time
- R10. User can also trigger evaluation on-demand at any time, not just after work cycles

### Skill & Command Generation

- R11. Commands/skills to add new agents to an existing flow on demand (e.g., "add a database expert agent to this flow")
- R12. Commands/skills to add new skills or commands to an existing flow (e.g., "add a deployment skill")
- R13. Generated skills/commands follow the same evaluation pipeline (R5-R7) before being added

## Success Criteria

- Given a project description, the system produces a working flow with domain-specific agents in under 10 minutes of interaction
- Generated agents pass the agent reviewer's quality checks without manual fixes in >80% of cases
- A user unfamiliar with compound engineering plugin structure can use this to create their first flow
- The self-improvement loop produces measurable improvements to agent instructions after 3+ work cycles

## Scope Boundaries

- Not building the actual project (e.g., the Czech app) — only the flow that builds the project
- Not replacing compound engineering's core commands (plan/work/review/compound) — building on top of them
- Not creating a GUI or web interface — this is CLI/agent-native
- Not targeting non-Claude-Code platforms in v1 (Cursor, Codex support is deferred)
- Agent evaluation is heuristic-based, not formal verification — "good enough" not "provably correct"

## Key Decisions

- **Interactive brainstorm over templates**: Rather than starting from role templates, the system discovers needs through conversation. This handles novel project types better than a fixed template library.
- **Both output formats**: Plugin folder for reuse, in-project for one-off flows. User chooses per project.
- **Three-gate evaluation**: Agent reviewer (static analysis) + dry-run (dynamic testing) + human approval. All three before an agent is committed.
- **Smart auto-compound**: Self-improvement runs after work cycles automatically, but an evaluation agent filters signal from noise. User can also trigger manually.
- **Phased execution**: Plan for full system, build in 3 phases (core, evaluation, self-improvement). Each phase is independently useful.

## Execution Phases

### Phase 1: Core Scaffold + Key Agents
- Flow architect agent (interactive brainstorm, roster generation)
- Agent generator agent (writes agent .md files from role descriptions)
- Folder structure scaffolder (creates plugin or in-project structure)
- CLAUDE.md generator (wires agents into compound loop)
- Basic commands: /fb:init (start new flow), /fb:add-agent (add agent to existing flow)

### Phase 2: Evaluation Pipeline
- Agent reviewer agent (static quality analysis)
- Dry-run simulator (test agents with sample tasks)
- Human approval workflow
- Commands: /fb:review-agent, /fb:test-agent, /fb:approve

### Phase 3: Self-Improvement Loop
- Evaluation/PO agent (assesses work cycles, proposes updates)
- Instruction updater (applies approved changes to agent files)
- Lessons-learned documenter (captures patterns in docs/solutions/)
- Commands: /fb:evaluate, /fb:compound

## Dependencies / Assumptions

- Assumes Claude Code plugin system and skill/command structure remain stable
- Assumes the compound engineering plugin is available as a reference and can be used alongside the flow builder
- Generated flows depend on Claude Code's Agent tool for sub-agent spawning

## Outstanding Questions

### Deferred to Planning

- [Affects R2][Technical] What's the minimal plugin.json / .claude-plugin structure needed for a generated plugin to be installable?
- [Affects R6][Needs research] What makes a good "sample task" for dry-run testing? Should the flow architect generate these during brainstorm, or should we have a generic task generator?
- [Affects R8-R9][Technical] How should the evaluation agent diff "before" and "after" agent instructions to track improvement over time?
- [Affects R3][Needs research] Should generated agents reference each other (e.g., "consult the domain expert agent") or stay independent? What coupling patterns work best?
- [Affects R2][Technical] For in-project output, how do we handle conflicts with existing .claude/skills or CLAUDE.md content?

## Next Steps

-> /ce:plan for structured implementation planning (Phase 1 first)
