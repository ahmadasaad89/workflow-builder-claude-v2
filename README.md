# Flow Builder

A Claude Code plugin that generates project-specific AI workflows with specialized agents.

## What It Does

Describe your project, and Flow Builder creates a complete compound engineering flow tailored to it — with domain experts, process agents, and everything wired into a plan-work-review-compound loop. Works for both **new projects** and **existing codebases**.

## Quick Start

```bash
# Install the plugin
claude /plugin install /path/to/workflow-builder-claude

# Create a flow for a new project
/fb:init Build a Czech language learning app

# Create a flow for an existing codebase
/fb:init I have an existing React app that needs better structure

# Add an agent to an existing flow
/fb:add-agent Add a database expert for schema design
```

## How It Works

### New Projects

1. **Interactive brainstorm** — The flow architect asks about your project: domain, goals, stack, constraints
2. **Agent roster** — Proposes which agents your project needs (domain experts + process roles)
3. **Choose output format** — Standalone plugin (reusable) or in-project (`.claude/` directory)
4. **Generate everything** — Agent files, skills, CLAUDE.md, folder structure
5. **Ready to use** — Your custom flow is immediately usable

### Existing Projects

1. **Auto-detect** — Recognizes existing codebases and switches to onboarding mode
2. **Pre-audit brainstorm** — Asks about project origin, domain, and pain points
3. **Codebase audit** — Scans for inconsistencies, code smells, missing patterns, and conventions
4. **Post-audit brainstorm** — Validates findings, surfaces hidden patterns, sets priorities
5. **Triage and fix** — Presents top issues one at a time with git-safe fix-verify-commit flow
6. **Generate grounded flow** — Agents get real project context from the audit; CLAUDE.md includes known debt and accepted patterns

## Example

For a "Czech language learning app", Flow Builder might generate:

| Agent | Role |
|-------|------|
| Czech Language Expert | Domain knowledge, translations, grammar rules |
| Project Manager | Planning, task breakdown, prioritization |
| UX Designer | Interaction design, user flows, accessibility |
| Developer | Implementation, code patterns, testing |
| QA Engineer | Test strategies, edge cases, quality gates |
| Product Owner | Evaluation, lessons learned, instruction updates |

## Components

| Type | Count | Description |
|------|-------|-------------|
| Agents | 5 (+3 reference) | flow-architect, agent-generator, agent-reviewer, dry-run-simulator, codebase-auditor. Reference patterns: flow-evaluator, instruction-updater, lessons-documenter |
| Skills | 4 | fb:init, fb:add-agent, fb-scaffold, fb:check-agents |
| Templates | 7 | plugin-json, agent, skill, claude-md, audit-report, evaluation-report, improvement-report |

## Quality Check

Generated agents pass through a quality check before being committed (`/fb:check-agents`):

1. **Static review** — Checks format compliance, content quality, cross-agent consistency
2. **Dry-run test** — Simulates agents with domain-specific tasks, evaluates output
3. **Human approval** — Results presented with approve/reject/fix options

This runs automatically during `/fb:init` and `/fb:add-agent`, or standalone with `/fb:check-agents`.

## Output Formats

**Standalone plugin** — A complete plugin directory with `.claude-plugin/plugin.json`, installable anywhere.

**In-project** — Files placed directly in your project's `.claude/` directory and CLAUDE.md.

## Self-Improvement Loop

Generated flows are **self-sustaining** — they don't need the Flow Builder plugin installed to improve. Each generated flow includes a `/project-compound` command that, after each plan-work-review cycle:

1. **Captures project knowledge** — Domain patterns, coding conventions, architectural decisions added to CLAUDE.md and `docs/solutions/`
2. **Evaluates agent performance** — Identifies recurring issues, filters signal from noise (3+ occurrences = act, 1 = note only)
3. **Proposes agent improvements** — Specific changes to agent instructions with before/after diffs
4. **Requires human approval** — All agent instruction changes go through an approval gate

## Roadmap

- **Phase 1** (complete): Core scaffold, agents, and commands
- **Phase 2** (complete): Evaluation pipeline (agent reviewer, dry-run testing, approval workflow)
- **Phase 3** (complete): Self-improvement loop (auto-evaluation, instruction updates, lessons learned)
- **Phase 4** (complete): Existing project onboarding (codebase audit, triage/fix, grounded agent generation)
