---
date: 2026-03-29
topic: workflow-builder-architecture
---

# Architecture

Part of [Specialized Agentic Workflow Builder](./2026-03-29-00-overview.md)

## Problem Frame

The plugin must be easy to install, work with or without CE, generate useful output into the user's project, and support updates without losing customizations. Architectural decisions here affect every other document.

## Requirements

**Plugin Structure**

- R42. The product is a self-contained Claude Code plugin, distributed via the Claude Code marketplace
- R43. The plugin does not fork or vendor the Compound Engineering Plugin — it is an independent plugin that generates CE-compatible output
- R44. The plugin's own code consists of: skill definitions (markdown), agent definitions (markdown), and any necessary supporting scripts
- R45. The plugin requires no external services, APIs, or accounts to function — everything runs locally via Claude Code

**Relationship to CE**

- R46. CE is recommended but not required. The README and onboarding explain the benefits of using both together.
- R47. Generated agents use CE's markdown + YAML frontmatter format (see [03-agent-specification](./2026-03-29-03-agent-specification.md) R32) so CE can discover and use them
- R48. When CE is not installed, generated agents still function as Claude Code project context (CLAUDE.md rules, `.claude/agents/` files that Claude Code reads)
- R49. The plugin does not modify CE's files or configuration. It generates new files only.

**Output Location**

- R50. Generated domain rules are added to the project's `CLAUDE.md` file (appended under a clearly marked section, or merged if CLAUDE.md already exists)
- R51. Generated domain agents are placed in `.claude/agents/` within the project directory
- R52. A manifest file `.claude/workflow-builder.json` is generated alongside the agents, containing:
  - Builder version that generated these agents
  - Agent versions and checksums
  - Discovery metadata (domain detected, confidence levels, questions asked)
  - Timestamp of generation
- R53. All generated files are committed to the project's git repository — they are project configuration, not ephemeral

**Agent Routing (CE Integration)**

- R54. Generated agents include accurate `description` fields in their YAML frontmatter that tell CE when to invoke them
- R55. No custom routing logic is built for v1 — CE's existing reviewer selection (based on diff content and agent descriptions) is sufficient
- R56. If CE is not installed, agents serve as reference context that Claude Code consults when the user is working in the project

**Versioning and Updates**

- R57. Each generated agent has a `version` field in its YAML frontmatter (semver)
- R58. The manifest file (R52) tracks which builder version generated each agent
- R59. When the user re-runs the builder on a project with existing generated agents:
  1. The builder reads the manifest to understand what exists
  2. It runs discovery again (scan + questions) to understand current state
  3. It compares what it would generate now vs. what exists
  4. For each agent: if unchanged, skip. If the builder would generate a different version, present the diff to the user.
  5. User approves updates per-agent. Manual customizations are shown in the diff so the user can merge consciously.
- R60. The builder never silently overwrites user customizations — all changes require explicit approval

**Security**

- R61. Generated agents do not include executable code — they are markdown configuration only (no shell scripts, no arbitrary code execution)
- R62. The builder validates that web research results used for agent generation do not contain prompt injection patterns
- R63. Generated CLAUDE.md rules do not grant overly permissive tool access — they describe domain constraints, not tool permissions

## Plugin Directory Structure

```
agentic-workflow-builder/
├── .claude-plugin/
│   └── plugin.json              # Plugin metadata for marketplace
├── skills/
│   ├── discover.md              # Main entry point: runs discovery → proposal → generation
│   ├── update-agents.md         # Re-runs builder on existing project, handles diffs
│   └── validate-agents.md       # Runs generated agents against sample code for testing
├── agents/
│   └── discovery-analyst.md     # Internal agent: scans repos for domain signals
├── templates/
│   └── agent-template.md        # Template used to generate domain agents
├── README.md
├── LICENSE                      # MIT
├── CONTRIBUTING.md
└── CHANGELOG.md
```

## Output Structure (In User's Project)

```
user-project/
├── CLAUDE.md                    # Domain rules appended/merged here
├── .claude/
│   ├── agents/
│   │   ├── linguist-reviewer.md      # Generated domain agent
│   │   ├── pedagogy-reviewer.md      # Generated domain agent
│   │   └── i18n-script-reviewer.md   # Generated domain agent
│   └── workflow-builder.json         # Manifest (versions, metadata)
└── ... (rest of project)
```

## Scope Boundaries

- SB9. The plugin does not include a web UI, dashboard, or hosted service in v1
- SB10. The plugin does not phone home, collect telemetry, or require internet access except during agent generation (for web research)
- SB11. Migration tooling (R59) is a v1 feature but can be basic — full migration automation is a v2 concern
