# Flow Builder

A Claude Code plugin that generates project-specific AI workflows with specialized agents.

## What It Does

Describe your project, and Flow Builder creates a complete compound engineering flow tailored to it — with domain experts, process agents, and everything wired into a plan-work-review-compound loop.

## Quick Start

```bash
# Install the plugin
claude /plugin install /path/to/workflow-builder-claude

# Create a new project flow
/fb:init Build a Czech language learning app

# Add an agent to an existing flow
/fb:add-agent Add a database expert for schema design
```

## How It Works

1. **Interactive brainstorm** — The flow architect asks about your project: domain, goals, stack, constraints
2. **Agent roster** — Proposes which agents your project needs (domain experts + process roles)
3. **Choose output format** — Standalone plugin (reusable) or in-project (`.claude/` directory)
4. **Generate everything** — Agent files, skills, CLAUDE.md, folder structure
5. **Ready to use** — Your custom flow is immediately usable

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
| Agents | 7 | flow-architect, agent-generator, agent-reviewer, dry-run-simulator, flow-evaluator, instruction-updater, lessons-documenter |
| Skills | 8 | fb:init, fb:add-agent, fb-scaffold, fb:review-agent, fb:test-agent, fb:approve, fb:evaluate, fb:compound |
| Templates | 6 | plugin-json, agent, skill, claude-md, evaluation-report, improvement-report |

## Evaluation Pipeline

Generated agents pass through a three-gate quality check before being committed:

1. **Static review** (`/fb:review-agent`) — Checks format compliance, content quality, cross-agent consistency
2. **Dry-run test** (`/fb:test-agent`) — Simulates agents with domain-specific tasks, evaluates output
3. **Human approval** (`/fb:approve`) — Combines both gates with a final approve/reject decision

## Output Formats

**Standalone plugin** — A complete plugin directory with `.claude-plugin/plugin.json`, installable anywhere.

**In-project** — Files placed directly in your project's `.claude/` directory and CLAUDE.md.

## Self-Improvement Loop

After each plan-work-review cycle, the flow compounds its knowledge:

1. **Evaluate** (`/fb:evaluate`) — Assesses agent performance, identifies recurring patterns, proposes improvements
2. **Document** — Captures lessons learned in `docs/solutions/` for future reference
3. **Update** — Applies approved changes to agent instructions, CLAUDE.md patterns, and conventions
4. **Approve** — All changes require human approval before being applied

## Roadmap

- **Phase 1** (complete): Core scaffold, agents, and commands
- **Phase 2** (complete): Evaluation pipeline (agent reviewer, dry-run testing, approval workflow)
- **Phase 3** (complete): Self-improvement loop (auto-evaluation, instruction updates, lessons learned)
