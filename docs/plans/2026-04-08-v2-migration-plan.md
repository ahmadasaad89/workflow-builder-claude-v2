---
date: 2026-04-08
updated: 2026-04-09
topic: v2-migration-from-brainstorm
source: docs/brainstorms/2026-03-29-*.md
status: active
---

# V2 Migration Plan: Aligning Flow Builder with Brainstorm Requirements

## Overview

This plan transforms the existing Flow Builder (v1) into the Specialized Agentic Workflow Builder (v2) based on decisions made during the brainstorming session (2026-03-29). The core shift: from generating **role-based teams with a custom workflow loop** to generating **domain-expert agents that work as passive context or plug into CE's existing workflow**.

## Guiding Principles

1. **Don't rebuild CE** — CE handles brainstorm → plan → work → review. We generate domain agents.
2. **Domain depth is the differentiator** — Structured reasoning, validation checklists, reference knowledge, quality gates. Not "you are an expert" prompts.
3. **CE-compatible but CE-independent** — Generated agents work without CE (as passive context). CE makes them more powerful.
4. **Scan first, ask second** — Minimize user effort. Infer from the repo, ask only what's missing.

## Change Inventory

### Phase 1: Agent Depth Model (Core Differentiator)

The most important change. Everything else builds on this.

#### 1.1 — Rework Agent Template

**File:** `templates/agent.template.md`

**Current structure:**
- YAML frontmatter (name, description, model)
- Examples
- Role description
- Core Responsibilities
- Working with Other Agents
- Output Format
- Quality Standards

**New structure (per R32-R33, updated with Claude Code native frontmatter support):**
```yaml
---
name: {{AGENT_SLUG}}
description: "{{AGENT_DESCRIPTION}}"
model: inherit
tools: {{TOOLS}}
maxTurns: {{MAX_TURNS}}
effort: {{EFFORT}}
generated_by: agentic-workflow-builder
version: "1.0.0"
domain: "{{DOMAIN}}"
category: domain-reviewer | domain-planner | domain-validator
---
```

**Frontmatter field guide (new fields):**

| Field | Purpose | Default by Category |
|-------|---------|-------------------|
| `tools` | Restrict available tools for safety | Reviewers: `Read, Grep, Glob` (read-only). Planners: `Read, Grep, Glob, Bash` |
| `maxTurns` | Limit agent execution time | Reviewers: `15`. Planners: `20` |
| `effort` | Set reasoning effort level | Reviewers: `high`. Planners: `medium` |

**Why restrict tools (R61, R63):** Domain reviewer agents should be read-only — they analyze code, they don't modify it. Restricting to `Read, Grep, Glob` prevents accidental writes and reduces security surface. Domain planners may need `Bash` for stack detection.

**Why `description` matters (R48, R54):** Claude Code discovers and auto-invokes agents based on the `description` field matching the current task context. This is THE routing mechanism — no roster agent or custom routing needed. Write descriptions in the format: "What this agent checks + when it should activate." Example: `"Validates Czech grammar accuracy, romanization consistency, and CEFR level matching. Use when reviewing code that touches language content, vocabulary data, or lesson structure."`

Body sections (in order):
1. **Purpose** — What this agent does and when it activates
2. **Scope** — What this agent reviews AND what it explicitly does NOT review (R34)
3. **Domain Context** — Embedded reference knowledge: standards, terminology, common pitfalls (R29)
4. **Validation Checklist** — Structured pass/fail criteria (R28, R30)
5. **Reasoning Patterns** — Decision trees for common domain decisions (R28)
6. **Escalation Rules** — When to auto-pass, flag for review, or block (R30, R31)
7. **Examples** — Concrete examples of issues this agent catches

**Drop from template:**
- "Working with Other Agents" section (CE handles orchestration; v2 agents do NOT reference each other)
- "Output Format" section (agents are reviewers, not producers)
- Generic "Core Responsibilities" framing (replaced by Validation Checklist + Reasoning Patterns)

**Carry forward from v1:** Include a Placeholder Guide table documenting each `{{PLACEHOLDER}}` token (required/optional, example value). Add post-generation validation that greps for unreplaced `{{` tokens (see `docs/solutions/architecture-design/flow-builder-plugin-meta-system.md` — prevention strategy #4).

#### 1.2 — Rework Agent Generator

**File:** `agents/workflow/agent-generator.md`

**Changes:**
- Stop generating role-based agents (PM, QA, Developer, UX Designer, PO)
- Generate only domain-focused agents in three categories (R35-R37):
  - **Domain Reviewer** — catches domain errors during code review
  - **Domain Planner** — augments planning with domain constraints
  - **Domain Validator** — checks domain content/data (deferred to v2, but template should support it)
- Agent content must include structured reasoning patterns and reference knowledge, not generic responsibilities
- Use web research results to populate Domain Context and Validation Checklist sections (R38-R41)
- Include citations where possible (R40)
- Flag uncertain claims as "needs domain expert verification" (R41)
- Write `description` fields optimized for Claude Code auto-invocation: "What it checks + when it activates" format (see 1.1 frontmatter guide)
- Set `tools`, `maxTurns`, `effort` per category defaults (see 1.1 frontmatter field guide)
- Agents must NOT reference other agents by name or path — each agent operates independently

#### 1.3 — Rework Agent Reviewer

**File:** `agents/workflow/agent-reviewer.md`

**Changes:**
- Update format compliance checks to match new agent template structure
- Add checks for:
  - Domain Context section has concrete facts, not generic platitudes
  - Validation Checklist has pass/fail criteria, not vague suggestions
  - Escalation Rules define clear thresholds
  - Scope section explicitly states what the agent does NOT cover
  - `generated_by`, `version`, `domain` fields present in frontmatter
- Remove cross-agent interaction checks (agents don't reference each other in v2)
- Keep: dry-run simulation compatibility, P1/P2/P3 severity model

---

### Phase 2: Discovery Workflow

#### 2.1 — Rework fb:init (Main Entry Point)

**File:** `skills/fb-init/SKILL.md`

**Major changes:**

**Remove:**
- Step 1 (Choose Output Format) — always project-local now (R50-R51)
- Step 1.5 (Pre-Audit Brainstorm 3 questions) — replaced by scan-first approach
- Step 1.7 (Full Codebase Audit) — replaced by domain signal scanning (R14)
- Step 1.8 (Post-Audit Brainstorm) — replaced by targeted gap-filling questions
- Step 1.9 (Triage and Fix) — removed entirely for v2 (SB2)
- Step 2 (6-question greenfield brainstorm) — replaced by 5-10 conversational questions focused on domain
- Step 4 (Scaffold Structure) — simplified, no standalone plugin option
- Step 7 (Generate Phase Skills) — removed entirely (SB1, SB3). No project-plan/work/review/compound generation.
- Step 8 roster saving — optional

**New flow:**

```
Step 0: Auto-detect existing project (keep, simplify)
  - If existing → brownfield path
  - If new → greenfield path

Step 1: Discovery
  Brownfield (R11-R14):
    1a. Scan repo for domain signals (spawn discovery-analyst agent)
        - Project structure, tech stack, domain signals
        - Identify domain(s) with confidence levels (R12)
        - Do NOT diagnose code quality (R14)
    1b. Ask 2-5 targeted gap-filling questions (R13)
        - Only ask about what couldn't be inferred

  Greenfield (R15-R17):
    1a. Conversational discovery: 5-10 questions
        - Project domain, users, challenges
        - Quality/accuracy requirements
        - Domain-specific concerns

Step 2: Domain Research (NEW — R18-R20)
  - Use LLM knowledge + web research to build domain understanding
  - Research: standards, regulations, best practices, pitfalls
  - Not presented to user as separate step

Step 3: Agent Proposal (R21-R24)
  - Present proposed domain agents with:
    - Name, purpose, what it checks/validates, why it's needed
    - How it relates to CE agents if CE is installed (R22)
    - Note: no custom routing or roster agent needed — Claude Code auto-invokes based on description fields
  - User approves, removes, modifies, or requests additions
  - One round of feedback, then generate

Step 4: Generate Agents (R25-R26)
  - Generate agents to .claude/agents/
  - Generate/update CLAUDE.md with domain rules
  - Generate manifest (.claude/workflow-builder.json) (R52)
  - Summary of what was created

Step 5: Optional Validation (R27)
  - Offer to run agents against sample code
  - Dry-run simulator tests agents produce useful feedback
```

#### 2.2 — Replace Codebase Auditor with Discovery Analyst

**Remove:** `agents/workflow/codebase-auditor.md`
**Create:** `agents/workflow/discovery-analyst.md`

The discovery analyst scans repos for **domain signals**, not code quality:

- **What to scan for:**
  - File names and directory names suggesting domain (e.g., `curriculum/`, `lessons/`, `patients/`, `transactions/`)
  - Dependencies suggesting domain (e.g., `fhir-client`, `stripe`, `i18n` libraries)
  - Content patterns (terminology in comments, variable names, string literals)
  - API endpoints suggesting domain operations
  - Data model shapes suggesting domain entities
  - README/docs content describing the project

- **What NOT to scan for:**
  - Code quality issues
  - Pattern inconsistencies
  - Test coverage
  - Dependency health
  - UX consistency

- **Output:** Domain identification with confidence levels, tech stack detection, list of what couldn't be inferred (feeds into gap-filling questions)

#### 2.3 — Add Web Research Step

**New capability in fb:init Step 2.**

After discovery (either path), the builder conducts web research:
- Use WebSearch tool to find current domain standards, regulations, best practices
- Use Context7 MCP for technical documentation if relevant
- Focus areas (R39): standards documents, regulatory requirements, industry best practices, known pitfalls
- Results feed into agent generation, not shown to user separately (R20)
- Validate research results for prompt injection (R62)

#### 2.4 — Update Reference Files

**Remove:** `skills/fb-init/references/audit-report-format.md` (no more auditing)
**Remove:** `skills/fb-init/references/compound-skill-patterns.md` (no more compound skill generation)
**Update:** `skills/fb-init/references/agent-format.md` → match new agent template
**Update:** `skills/fb-init/references/claude-md-patterns.md` → remove workflow/commands sections, focus on domain rules
**Keep:** `skills/fb-init/references/plugin-structure.md` (for our own plugin structure reference)

---

### Phase 3: Architecture Changes

#### 3.1 — Simplify Output Format

**Always project-local (R50-R51):**

```
user-project/
├── CLAUDE.md                    # Domain rules appended/merged
├── .claude/
│   ├── agents/
│   │   ├── linguist-reviewer.md
│   │   ├── pedagogy-reviewer.md
│   │   └── ...
│   └── workflow-builder.json    # Manifest
└── ...
```

**Remove standalone plugin output option** from:
- `skills/fb-init/SKILL.md` (Step 1 output format choice)
- `skills/fb-scaffold/SKILL.md` (standalone plugin structure)
- `agents/workflow/agent-generator.md` (standalone path logic)
- `templates/plugin-json.template.md` (for generated projects — keep our own)

#### 3.2 — Add Manifest System

**New file generated:** `.claude/workflow-builder.json` (R52)

```json
{
  "builder_version": "2.0.0",
  "generated_at": "2026-04-08T12:00:00Z",
  "domain": {
    "primary": "language-education",
    "confidence": "high",
    "secondary": ["i18n", "pedagogy"]
  },
  "agents": [
    {
      "name": "linguist-reviewer",
      "version": "1.0.0",
      "category": "domain-reviewer",
      "checksum": "sha256:...",
      "generated_at": "2026-04-08T12:00:00Z"
    }
  ],
  "claude_md_section": "## Domain: Language Education",
  "discovery": {
    "path": "brownfield",
    "questions_asked": 3,
    "web_research_performed": true
  }
}
```

#### 3.3 — Add Version Fields and Tool Restrictions to Generated Agent Frontmatter

Per R32, R57, and Claude Code native agent spec:
```yaml
---
name: linguist-reviewer
description: "Validates Czech grammar accuracy, romanization consistency, and CEFR level matching. Use when reviewing code that touches language content, vocabulary data, or lesson structure."
model: inherit
tools: Read, Grep, Glob
maxTurns: 15
effort: high
generated_by: agentic-workflow-builder
version: "1.0.0"
domain: language-education
category: domain-reviewer
---
```

**Note on `description`:** This is the primary routing mechanism. Claude Code reads this field and auto-invokes the agent when the user's task matches the description context. CE does NOT auto-discover agents from `.claude/agents/` — CE uses its own fixed roster. Our agents work via Claude Code's native mechanism, which functions with or without CE installed.

#### 3.4 — Add Update Skill

**New file:** `skills/update-agents/SKILL.md` (R59)

Flow:
1. Read `.claude/workflow-builder.json` manifest
2. Re-run discovery (scan + questions)
3. Generate what agents would look like now
4. Diff against existing agents
5. Present per-agent diffs to user
6. User approves/rejects per agent
7. Update manifest with new versions

#### 3.5 — Rework CLAUDE.md Generation

**Current:** Generates a full workflow document with Agent Roster table, Workflow phases, Commands section, Conventions, Patterns.

**New:** Generates a domain-focused section to append to the user's CLAUDE.md.

**Why CLAUDE.md still matters (even though Claude Code discovers agents natively):**
CLAUDE.md is NOT needed for agent discovery — Claude Code handles that via `.claude/agents/` frontmatter descriptions. CLAUDE.md IS needed for:
1. **Domain rules that apply to ALL Claude interactions** — not just when a specific agent is invoked (e.g., "all Czech text must use diacritics" applies when writing code, not just during review)
2. **Human-readable summary** of what was generated and why — helps developers understand their domain setup
3. **Domain constraints** that should be enforced during code writing, planning, and review alike

**Generated section:**

```markdown
## Domain: [Domain Name]

[One paragraph describing the domain context and why it matters for this project]

### Domain Rules

- [Rule derived from domain analysis — e.g., "All Czech text must use proper diacritics (háčky and čárky)"]
- [Rule — e.g., "Vocabulary items must be tagged with CEFR levels (A1-C2)"]
- [Rule — e.g., "Spaced repetition intervals must follow SM-2 or FSRS algorithms"]

### Domain Agents

| Agent | What It Checks | When It Activates |
|-------|---------------|-------------------|
| linguist-reviewer | Romanization consistency, grammar accuracy, CEFR level matching | Code review touching content data |
| pedagogy-reviewer | Curriculum sequencing, difficulty progression, SRS implementation | Code review touching lesson structure |

### Domain Constraints

- [Constraint — e.g., "UI must support RTL layouts for Arabic/Hebrew target languages"]
- [Constraint — e.g., "Never hardcode language-specific strings — all text through i18n"]

### Tips

- Domain agents activate automatically when your task matches their description
- For comprehensive domain review, ask Claude to "review this from all domain angles" — Claude can spawn an [agent team](https://code.claude.com/docs/en/agent-teams) to run domain reviewers in parallel
```

**Remove from generated CLAUDE.md:**
- Workflow phases (Plan/Work/Review/Compound) — CE's concern
- Commands section — we don't generate commands
- Agent interaction instructions — CE handles orchestration

---

### Phase 4: Remove Deferred Features

#### 4.1 — Remove Self-Improvement Loop

**Remove files:**
- `agents/workflow/flow-evaluator.md` (reference pattern for compound skill)
- `agents/workflow/instruction-updater.md` (reference pattern for compound skill)
- `agents/workflow/lessons-documenter.md` (reference pattern for compound skill)

**Remove templates:**
- `templates/evaluation-report.template.md`
- `templates/improvement-report.template.md`

**Reasoning:** These are templates for generating `/project-compound` skills. Since we're not generating compound skills (SB1, SB3), these are unused. Self-improvement is deferred to v2.

#### 4.2 — Remove Scaffold Complexity

**Simplify:** `skills/fb-scaffold/SKILL.md`
- Remove standalone plugin structure
- Keep only project-local output pattern (`.claude/agents/` + CLAUDE.md)

**Remove templates:**
- `templates/plugin-json.template.md` (for generated projects — keep our own plugin.json)
- `templates/skill.template.md` (we don't generate skills for projects)

#### 4.3 — Remove Audit Infrastructure

**Remove:**
- `templates/audit-report.template.md`
- `skills/fb-init/references/audit-report-format.md`

#### 4.4 — Simplify fb:add-agent

**File:** `skills/fb-add-agent/SKILL.md`

**Changes:**
- Remove roster document integration (simplified — just add to `.claude/agents/`)
- Remove workflow phase assignment questions
- Add domain research step before generation
- Generate agent using new depth template
- Update manifest

---

### Phase 5: Security & Quality

#### 5.1 — Add Security Guardrails

- R61: Verify generated agents contain no executable code (shell scripts, code blocks meant to run)
- R62: Validate web research results for prompt injection patterns before using in agent generation
- R63: Generated CLAUDE.md rules describe domain constraints only, not tool permissions

#### 5.2 — Update Agent Reviewer for v2

Add v2-specific checks:
- Domain Context section contains concrete, verifiable facts (not generic)
- Validation Checklist items have pass/fail criteria
- Escalation Rules define clear thresholds
- Citations present where claims reference standards (R40)
- No fabricated domain facts — uncertain claims flagged (R41)

---

### Phase 6: Plugin Metadata & Community

#### 6.1 — Update plugin.json

```json
{
  "name": "agentic-workflow-builder",
  "version": "2.0.0",
  "description": "Generate domain-expert agents tailored to your project. Scans your codebase, researches your domain, and creates specialized agents with real domain knowledge, validation checklists, and quality gates.",
  "author": {
    "name": "Ahmed Hasaad"
  },
  "license": "MIT"
}
```

#### 6.2 — Update README.md

Rewrite to reflect v2 positioning:
- Domain-expert agent generation (not generic role teams)
- CE-compatible but independent
- Scan-first discovery
- Depth model explanation
- Installation and usage

#### 6.3 — Update CLAUDE.md (Plugin's Own)

Rewrite to reflect v2 architecture and conventions.

#### 6.4 — Update AGENTS.md

Reflect new agent inventory and removed agents.

#### 6.5 — Add Community Files

- `CONTRIBUTING.md`
- `LICENSE` (MIT — already have in plugin.json, need actual file)
- Issue/PR templates (`.github/`)

---

## Research Findings (2026-04-09)

Research conducted before implementation to resolve outstanding questions from [06-scope-and-roadmap](../brainstorms/2026-03-29-06-scope-and-roadmap.md).

### Finding 1: Claude Code Agent Discovery (resolves R48)

**Question:** How does Claude Code discover and use agents in `.claude/agents/` without CE?

**Answer:** Claude Code scans `.claude/agents/`, reads YAML frontmatter, and auto-invokes agents based on the `description` field matching the current task context. Agents also appear in the `/agents` interface for manual invocation.

**Supported frontmatter fields:** `name`, `description`, `model`, `effort`, `maxTurns`, `tools`, `disallowedTools`, `skills`, `memory`, `background`, `isolation`

**Source:** Claude Code documentation via Context7 (code.claude.com/docs/en/best-practices, code.claude.com/docs/en/plugins-reference, code.claude.com/docs/en/sub-agents)

**Impact on plan:** No roster agent or custom routing needed. The `description` field IS the routing mechanism. Phase 1 updated to include frontmatter field guide. Phase 3.3 updated with routing note.

### Finding 2: CE Reviewer Selection (resolves R54)

**Question:** How does CE select which reviewer agents to invoke? What description patterns trigger selection?

**Answer:** CE uses a **fixed roster of plugin-shipped agents** (30+ built-in agents like `kieran-rails-reviewer`, `security-sentinel`, `architecture-strategist`). CE's `/ce:review` spawns from its own built-in set — it does NOT auto-discover custom agents from `.claude/agents/`. Custom agents need to be explicitly wired into CE's configuration.

**Impact on plan:** Our generated domain agents work via Claude Code's native auto-invocation, not through CE. This means:
- Agents work **with or without CE installed** (core requirement R48, R6)
- CE and our agents are complementary, not competing
- No CE integration hacks needed — both systems coexist naturally
- The `description` field quality is critical since it drives all auto-invocation

### Finding 3: Agent Teams (new capability)

**Question:** How do Claude Code agent teams relate to our work?

**Answer:** Agent teams (https://code.claude.com/docs/en/agent-teams) coordinate multiple Claude Code instances working in parallel:
- A **team lead** coordinates work, spawns teammates, manages a shared task list
- Communication via a **Mailbox system** with automatic dependency resolution
- Initiated by **user request OR Claude's proposal** — user approval always required
- Each teammate runs in **its own context window** (unlike subagents which share context)
- Different from subagents — these are independent sessions

**Impact on plan:** Agent teams are complementary to our work. We don't need to build orchestration — users can leverage agent teams natively to run multiple domain reviewers in parallel. Our agents should be designed to work well both solo (auto-invoked by description) and as team members (assigned by a team lead). Added a "Tips" section to the generated CLAUDE.md template mentioning agent teams.

### Finding 4: Tool Restrictions in Frontmatter (resolves R32)

**Question:** Should generated agents declare tool permissions in their YAML frontmatter?

**Answer:** Yes. Claude Code supports `tools` and `disallowedTools` in agent frontmatter. Domain reviewers should be restricted to read-only tools (`Read, Grep, Glob`) for safety (R61). Domain planners may need `Bash` for stack detection.

**Impact on plan:** Phase 1.1 updated with `tools`, `maxTurns`, `effort` fields and a category-based defaults table.

---

### Resolved Outstanding Questions

| Question | Requirement | Resolution |
|----------|-------------|------------|
| How does Claude Code discover agents in `.claude/agents/`? | R48 | Auto-invocation via `description` field matching task context |
| How does CE select reviewer agents? | R54 | Fixed roster of plugin-shipped agents; our agents use Claude Code's native mechanism instead |
| Should agents declare tool permissions? | R32 | Yes — `tools` field in frontmatter, restricted by category |
| What signals should repo scanner look for? | R11 | Partially addressed in 2.2 (file names, dependencies, content, APIs, data models, docs) |
| How should web research be implemented? | R18 | WebSearch tool + Context7 MCP for technical docs |
| Exact schema for workflow-builder.json? | R52 | Provided in 3.2 — sufficient for implementation |

### Institutional Learnings Applied

From `docs/solutions/architecture-design/flow-builder-plugin-meta-system.md`:

1. **AskUserQuestion enforcement** — Every interactive agent/skill must include exact tool call syntax as code block examples. Applies to discovery-analyst and reworked fb:init.
2. **No cross-agent references** — v2 agents operate independently (even simpler than v1's "role name, not file path" convention). Template must enforce this.
3. **Placeholder Guide table** — New depth-model template needs documented `{{PLACEHOLDER}}` tokens with required/optional flags and examples.
4. **Post-generation validation** — Grep for unreplaced `{{` tokens after agent generation.
5. **Signal threshold for updates** — The update-agents skill (R59) should not present noise diffs. Skip changes that are only whitespace or minor rewording.

---

## File Change Summary

### Files to Create
- `agents/workflow/discovery-analyst.md` (replaces codebase-auditor)
- `skills/update-agents/SKILL.md` (new — handles versioned updates)
- `CONTRIBUTING.md`
- `LICENSE`
- `.github/ISSUE_TEMPLATE/bug_report.md`
- `.github/ISSUE_TEMPLATE/feature_request.md`
- `.github/pull_request_template.md`

### Files to Significantly Rewrite
- `templates/agent.template.md` (new depth model)
- `agents/workflow/agent-generator.md` (domain agents, not role teams)
- `agents/workflow/agent-reviewer.md` (new format checks)
- `skills/fb-init/SKILL.md` (entire flow restructured)
- `skills/fb-init/references/agent-format.md` (match new template)
- `skills/fb-init/references/claude-md-patterns.md` (domain-focused)
- `skills/fb-scaffold/SKILL.md` (simplified, project-local only)
- `skills/fb-add-agent/SKILL.md` (simplified, domain-focused)
- `skills/fb-check-agents/SKILL.md` (updated for new agent format)
- `.claude-plugin/plugin.json` (new name, v2.0.0)
- `README.md` (complete rewrite)
- `CLAUDE.md` (reflect v2 architecture)
- `AGENTS.md` (reflect new agent inventory)

### Files to Remove
- `agents/workflow/codebase-auditor.md` (replaced by discovery-analyst)
- `agents/workflow/flow-architect.md` (discovery logic moves into fb:init)
- `agents/workflow/flow-evaluator.md` (self-improvement deferred)
- `agents/workflow/instruction-updater.md` (self-improvement deferred)
- `agents/workflow/lessons-documenter.md` (self-improvement deferred)
- `templates/audit-report.template.md` (no more auditing)
- `templates/evaluation-report.template.md` (self-improvement deferred)
- `templates/improvement-report.template.md` (self-improvement deferred)
- `templates/plugin-json.template.md` (don't generate plugins for projects)
- `templates/skill.template.md` (don't generate skills for projects)
- `templates/claude-md.template.md` (replaced by inline generation in fb:init)
- `skills/fb-init/references/audit-report-format.md` (no more auditing)
- `skills/fb-init/references/compound-skill-patterns.md` (no compound skills)
- `docs/brainstorms/2026-03-19-flow-builder-requirements.md` (superseded by v2 brainstorm)
- `docs/brainstorms/2026-03-23-existing-project-onboarding-requirements.md` (superseded)
- `docs/plans/2026-03-19-*.md` (v1 plans, superseded)
- `docs/plans/2026-03-20-*.md` (v1 plans, superseded)
- `docs/plans/2026-03-23-*.md` (v1 plans, superseded)
- `docs/solutions/architecture-design/flow-builder-plugin-meta-system.md` (v1 architecture)

### Files to Keep (Mostly Unchanged)
- `agents/workflow/agent-reviewer.md` (updated, not replaced)
- `agents/workflow/dry-run-simulator.md` (keep — quality gate)
- `skills/fb-init/references/plugin-structure.md` (for our own plugin reference)

---

## Implementation Order

Recommended sequence for implementation:

1. **Phase 1: Agent Depth Model** — This is the foundation. Everything depends on the new template.
2. **Phase 4: Remove Deferred Features** — Clean house before rebuilding. Remove unused files.
3. **Phase 2: Discovery Workflow** — Rebuild fb:init with new flow.
4. **Phase 3: Architecture Changes** — Manifest, versioning, CLAUDE.md generation, update skill.
5. **Phase 5: Security & Quality** — Add guardrails and update reviewer.
6. **Phase 6: Plugin Metadata & Community** — README, plugin.json, community files.

Each phase can be tested independently. Phase 1+4 together form the "clean slate" that Phase 2+3 build on.

---

## Requirement Traceability

| Requirement | Addressed In |
|---|---|
| R1-R3 (Value prop) | Phase 1 (agent depth) |
| R4-R6 (Target users) | Phase 6 (README, docs) |
| R7 (Under 10 min) | Phase 2 (discovery flow) |
| R8-R10 (UX) | Phase 2 (fb:init rework) |
| R11-R14 (Brownfield scan) | Phase 2 (discovery-analyst) |
| R15-R17 (Greenfield discovery) | Phase 2 (fb:init rework) |
| R18-R20 (Web research) | Phase 2 (new step in fb:init) |
| R21-R24 (Agent proposal) | Phase 2 (fb:init Step 3) |
| R25-R27 (Generation) | Phase 2 (fb:init Step 4-5) |
| R28-R31 (Agent depth) | Phase 1 (template + generator) |
| R32-R34 (Agent structure) | Phase 1 (template) |
| R35-R37 (Agent categories) | Phase 1 (generator) |
| R38-R41 (Knowledge generation) | Phase 1 + Phase 2 (web research) |
| R42-R45 (Plugin structure) | Phase 6 (plugin.json, structure) |
| R46-R49 (CE relationship) | Phase 3 (CLAUDE.md, output format) + Research Finding 2 (CE uses fixed roster; our agents use Claude Code native routing) |
| R50-R53 (Output location) | Phase 3 (project-local, manifest) |
| R54-R56 (Agent routing) | Phase 1 (description fields in agents) + Research Finding 1 (description-based auto-invocation) + Research Finding 2 (CE coexistence) |
| R57-R60 (Versioning) | Phase 3 (manifest, update skill) |
| R61-R63 (Security) | Phase 5 |
| SB1-SB4 (Scope boundaries) | Phase 4 (removals) |
| SC1-SC5 (Success criteria) | Cross-cutting — validated by testing |
