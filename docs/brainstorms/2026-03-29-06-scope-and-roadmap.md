---
date: 2026-03-29
topic: workflow-builder-scope-and-roadmap
---

# Scope and Roadmap

Part of [Specialized Agentic Workflow Builder](./2026-03-29-00-overview.md)

## v1 Scope (Initial Release)

v1 delivers the core loop: discover a project's domain and generate useful domain-expert agents.

### What's In

**Discovery**
- Brownfield: repo scanning for domain signals → targeted gap-filling questions (R11-R14)
- Greenfield: conversational discovery session (R15-R17)
- Domain research via LLM + web search (R18-R20)

**Agent Generation**
- Domain reviewer agents with structured reasoning + reference knowledge (R28-R34)
- Domain planner augmentation agents (R36)
- CE-compatible markdown format with versioned YAML frontmatter (R32)
- Project-local output: CLAUDE.md rules + `.claude/agents/` files (R50-R51)

**Agent Proposal UX**
- Present full proposal with explanations → user review → one round of feedback → generate (R21-R24)
- Optional validation run against existing code (R27)

**Update Mechanism**
- Manifest-based version tracking (R52, R57-R58)
- Re-run discovery with diff-based update proposal (R59)
- User approves changes per-agent (R60)

**Distribution**
- Claude Code marketplace plugin (R42)
- MIT license, fully open-source (SB4)

**Community Essentials**
- README, LICENSE, CONTRIBUTING.md, issue/PR templates

### What's Out (Deferred)

| Deferred Item | Why | Target |
|---|---|---|
| Code diagnosis/fixing (brownfield) | Separate concern from domain agent generation. CE's reviewers already cover code quality. | v2 |
| Custom slash commands and domain skills | Layers 3-4 of depth model. v1 focuses on agents and rules. | v2 |
| Domain validators (standalone skills) | Requires custom skill infrastructure. | v2 |
| Smart routing / custom orchestration | CE's existing routing is sufficient for v1. | v2 if needed |
| Hosted service / SaaS layer | Deferred monetization. Build value first. | Future |
| Team sharing / agent registry | Requires hosted infrastructure. | Future |
| Agent analytics / telemetry | Requires hosted infrastructure. No telemetry in v1. | Future |
| Pre-built domain packs | AI + web research handles any domain. Curated packs can come later from community contributions. | Community-driven |
| Web UI / dashboard | CLI-first, plugin-native. | Future if needed |

## v2 Vision (Post-Launch)

Based on user feedback and adoption patterns:

**Layer 3: Domain-Specific Skills**
- Custom slash commands: `/validate-content`, `/review-curriculum`, `/test-domain-edge-cases`
- Domain-specific validation scripts that run as part of CI
- Integration with domain MCP servers (e.g., HMCP for healthcare projects)

**Layer 4: Workflow Transformation**
- Domain-aware planning: `ce:plan` asks different questions based on domain agents
- Domain-aware work: `ce:work` enforces domain constraints during implementation
- Domain-specific commit conventions and PR templates

**Brownfield Diagnosis**
- Code quality analysis through a domain lens
- Fix-or-document workflow for domain-specific issues
- Migration assistance for projects adopting domain agents after significant development

## Non-Goals (Not Just Deferred — Not This Product)

- NG1. This product does not replace CE's development workflows. CE handles brainstorm → plan → work → review. We handle domain agent generation.
- NG2. This product does not generate application code, scaffolding, or boilerplate. It generates agent configuration.
- NG3. This product does not compete with AI coding tools (Cursor, Cline, etc.). It enhances Claude Code specifically.
- NG4. This product does not provide domain consulting or guarantee domain correctness. Agents augment human expertise; they don't replace it.
- NG5. This product does not lock users in. Generated agents are plain markdown files. Users can modify, delete, or replace them at any time.

## Outstanding Questions

### Deferred to Planning

- [Affects R11][Needs research] What specific signals should the repo scanner look for to identify domains? File names, dependencies, content patterns, API calls?
- [Affects R18][Technical] How should web research be implemented? MCP tools, direct web search, or Context7-style documentation fetching?
- [Affects R32][Technical] Should generated agents declare tool permissions in their YAML frontmatter, or leave tool access to Claude Code's default behavior?
- [Affects R52][Technical] What's the exact schema for `workflow-builder.json`? What metadata is needed for the update mechanism?
- [Affects R48][Needs research] How does Claude Code discover and use agents in `.claude/agents/` without CE? What's the native Claude Code mechanism?
- [Affects R54][Needs research] How exactly does CE select which reviewer agents to invoke? What description patterns trigger selection?

## Next Steps

→ `/ce:plan` for structured implementation planning
