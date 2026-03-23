---
date: 2026-03-23
topic: existing-project-onboarding
---

# Existing Project Onboarding for Flow Builder

## Problem Frame

The Flow Builder currently assumes greenfield projects — it asks "what are you building?" and generates agents from scratch. But many real projects are existing codebases (especially vibe-coded ones) that have reached a point where AI struggles to add features consistently. These projects need a flow that first understands what exists, identifies structural problems, and then supervises ongoing work with full awareness of the codebase's state.

Users with existing projects need a way to:
1. Get their codebase analyzed for issues that prevent reliable AI-assisted development
2. Fix critical issues before layering on a workflow
3. Generate agents that are grounded in the real codebase, not hypothetical requirements

## Requirements

### Auto-Detection

- R1. `fb:init` auto-detects when run in a directory with an existing project (package.json, src/, etc.) and asks the user whether to analyze the existing codebase or start fresh
- R2. No separate command needed — same entry point for greenfield and existing projects

### Pre-Audit Brainstorm

- R3. Before scanning, ask 3 quick context questions using AskUserQuestion popups:
  - **Q1 — Origin**: How the project got here (vibe-coded / grew organically / inherited / other)
  - **Q2 — Domain**: What the project does — options derived from detected signals (package.json, README) plus free-text other
  - **Q3 — Pain points** (multiSelect): What frustrates the user most (AI breaks things / no consistency / hard to navigate / specific problem areas / other)
- R4. Pre-brainstorm answers inform the audit — e.g., "vibe-coded" sets expectations for the auditor, "inherited" makes it look harder for intentional-but-undocumented patterns

### Codebase Audit

- R5. A new `codebase-auditor` agent in the Flow Builder plugin scans the project for:
  - File structure and organization
  - Component/module separation (or lack thereof)
  - Pattern consistency (state management, styling, error handling, etc.)
  - Design system presence or absence
  - Test coverage
  - Dependency health
  - UX consistency signals (if applicable)
  - Code smells and anti-patterns
- R6. The auditor produces categorized findings, each with: description, severity (critical/warning/info), scope (which files/how many), and suggested approach
- R7. The auditor uses pre-brainstorm context to interpret findings — a pattern in a vibe-coded project is likely accidental, the same pattern in an inherited project might be intentional

### Post-Audit Brainstorm

- R8. After the audit, ask 2-3 validation questions using AskUserQuestion:
  - **Q4 — Validate findings**: Show top 5 critical findings, ask if anything is surprising, wrong, or missing. Options: "Looks right" / "Some are intentional" / "You're missing something" — follow up if user flags intentional patterns or gaps
  - **Q5 — Hidden patterns**: Show 2-3 detected patterns that could be intentional, ask which to keep vs. treat as debt. Options: "Keep all" / "Some are intentional" / "None — all accidental"
  - **Q6 — Priority**: Given what both sides now know, what matters most? Options: "Get healthy first" / "Start features now, improve gradually" / "Focus on specific area" (free text)

### Triage and Fix

- R9. Present top 5 critical issues with option to expand ("Show all N issues")
- R10. Triage options: "Fix critical issues one by one" / "Document all as known debt" / "Pick which to fix"
- R11. Fixes happen one issue at a time — present the issue, proposed approach, user approves, fix is applied, user verifies the result, then move to next issue
- R12. User can bail out of fixing at any point — remaining issues become documented debt in CLAUDE.md
- R13. Nothing is lost — all findings (fixed and unfixed) are captured and feed into agent generation

### Roster and Flow Generation

- R14. After triage/fixes, propose an agent roster based on both the user's answers and audit findings — no additional 6-question brainstorm needed for existing projects
- R15. The roster naturally includes agents suited to the project's state (e.g., a vibe-coded project might get a code architect agent; a well-structured one might not)
- R16. Generated agents have initial knowledge grounded in the real codebase — existing patterns, known debt, conventions extracted from actual code
- R17. CLAUDE.md includes a "Known Debt" or "Codebase Health" section documenting unfixed issues for agent awareness
- R18. From this point, the flow works identically to greenfield: scaffold, generate agents, generate skills, compound loop

### First Work Cycle Integration

- R19. If user chose "fix first," the first `/project-plan` automatically targets remaining issues from the audit
- R20. If user chose "document and move on," feature work starts immediately but agents avoid making documented debt worse

## Success Criteria

- A user with a messy vibe-coded project can run `/fb:init`, go through the onboarding, and get a working flow in one session
- The audit catches the top structural issues that would cause AI to produce inconsistent work
- Agents generated for existing projects produce noticeably better output than generic agents would, because they're grounded in the real codebase
- The flow never fails on a messy codebase — it adapts to it

## Scope Boundaries

- Not building a standalone code analysis tool — the audit is a means to generate better agents
- Not fixing every issue — the audit surfaces problems, the user decides what to fix
- Not supporting massive enterprise codebases (stretch goal for later) — primary target is vibe-coded and medium-sized projects
- Not changing the generated flow structure — existing projects get the same plan/work/review/compound loop as greenfield

## Key Decisions

- **Single entry point**: `fb:init` auto-detects existing projects rather than requiring a separate command. Reduces cognitive load.
- **Brainstorm sandwich**: Pre-audit questions give the auditor context, post-audit questions validate findings and catch hidden patterns. Both halves are better together.
- **One fix at a time**: Fixes are applied sequentially with user verification, not batched. User can bail out anytime.
- **New FB agent for audit**: `codebase-auditor` is a Flow Builder agent (like flow-architect, agent-reviewer) — reusable across projects, follows the same pattern as other FB agents.
- **Roster proposed, not brainstormed**: For existing projects, skip the 6-question brainstorm. The audit + pre/post brainstorm provides enough context to propose a roster directly. User still approves/adjusts.

## Dependencies / Assumptions

- The audit agent needs to be stack-aware — it should know what "good structure" looks like for Next.js vs. Rails vs. Python, etc.
- The fix-one-at-a-time flow requires the agent to produce focused, verifiable changes (not sweeping refactors)

## Outstanding Questions

### Deferred to Planning

- [Affects R5][Needs research] What specific checks should the codebase-auditor perform for different stacks? Need to research common patterns per framework.
- [Affects R6][Technical] How should audit findings be structured internally — as a markdown report, structured data, or both?
- [Affects R11][Technical] How granular should fixes be? A "no component separation" fix across 14 files is too big for one step — should the auditor break large issues into sub-tasks?
- [Affects R17][Technical] What's the best format for the "Known Debt" section in CLAUDE.md — table, checklist, or prose?

## Next Steps

-> `/ce:plan` for structured implementation planning
