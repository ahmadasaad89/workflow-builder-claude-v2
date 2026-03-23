---
title: "feat: Existing Project Onboarding for Flow Builder"
type: feat
status: completed
date: 2026-03-23
origin: docs/brainstorms/2026-03-23-existing-project-onboarding-requirements.md
---

# Existing Project Onboarding for Flow Builder

## Overview

Extend `fb:init` to support existing codebases — auto-detect, audit, fix critical issues, and generate a flow grounded in the real project. Primary target: vibe-coded projects where AI struggles to add features consistently.

## Problem Statement

The Flow Builder assumes greenfield projects. Users with existing codebases (especially vibe-coded ones) need a flow that understands what's already there — its structure, patterns, debt, and conventions — before layering on agents and a compound loop. Without this, generated agents produce generic advice disconnected from the codebase reality (see origin: `docs/brainstorms/2026-03-23-existing-project-onboarding-requirements.md`).

## Proposed Solution

Add an existing-project branch to `fb:init` with:
1. Auto-detection of existing codebases
2. A "brainstorm sandwich" — user context before the audit, validation after
3. A codebase-auditor agent that produces categorized findings
4. A one-at-a-time fix flow with bail-out support
5. A roster proposal based on audit findings (skipping the 6-question brainstorm)
6. Agents grounded in real codebase knowledge + a Known Debt section in CLAUDE.md

## Technical Approach

### Architecture

The existing `fb:init` flow gains a branch at the start. If an existing project is detected and the user confirms, Steps 0–1.9 run the audit path, then rejoin the main flow at Step 3 (roster review). No existing steps are removed — they still run for greenfield projects.

A new `codebase-auditor` runtime agent joins the 4 existing runtime agents in `agents/workflow/`.

### Implementation Phases

#### Phase 1: Codebase Auditor Agent

Create the core audit capability.

**Files to create:**

1. `agents/workflow/codebase-auditor.md` — New runtime agent

   The agent follows the same format as existing agents (YAML frontmatter with name/description/model:inherit, examples block, role description, responsibilities, output format, quality standards).

   **Core Responsibilities:**
   - Scan project structure (file organization, directory layout, depth)
   - Detect stack and framework (package.json, Cargo.toml, pyproject.toml, Gemfile, go.mod, etc.)
   - Analyze pattern consistency (state management, styling, error handling, naming)
   - Check for design system / component library presence
   - Assess test coverage (test files, test framework config)
   - Identify code smells (large files, mixed concerns, duplication)
   - Detect dependency health (outdated, unused, conflicting)
   - Surface UX consistency signals (if frontend project)

   **Stack awareness:** The auditor has two tiers of checks:
   - **Universal checks** (always run): File organization, naming consistency, separation of concerns, code duplication, dead code, test coverage presence, dependency count/health. These work for any language/framework including plain HTML/JS.
   - **Framework-specific checks** (conditional): React component patterns, Next.js routing conventions, Rails MVC separation, Python package structure, etc. Only activated when the framework is detected. If no framework is recognized, only universal checks run — the agent does NOT hallucinate framework-specific advice.

   **Audit finding structure:** Each finding is a structured entry in a markdown report:

   ```markdown
   ### [FINDING-ID]: [Title]
   - **Severity:** critical | warning | info
   - **Category:** structure | consistency | testing | dependencies | ux | patterns
   - **Scope:** [N] files affected — [file list or pattern]
   - **Description:** [What's wrong and why it matters]
   - **Suggested approach:** [How to fix it, at a high level]
   - **Actionable units:** [If scope > 5 files, break into 3-5 sub-tasks of 3-5 files each]
   - **Status:** open
   ```

   Large findings (scope > 5 files) MUST be broken into actionable units. "No component separation across 14 files" becomes sub-tasks like "Extract header component (3 files)", "Extract sidebar component (2 files)", etc. Each sub-task is fixable and verifiable independently.

   **Output format:** A structured audit report saved to `docs/audits/{date}-initial-audit.md`:

   ```markdown
   # Codebase Audit: [Project Name]

   **Date:** [YYYY-MM-DD]
   **Stack:** [detected stack]
   **Project origin:** [from pre-brainstorm Q1]
   **Files scanned:** [count]
   **Findings:** [count] ([X] critical, [Y] warning, [Z] info)

   ## Summary

   | Category | Critical | Warning | Info |
   |----------|----------|---------|------|
   | Structure | [N] | [N] | [N] |
   | Consistency | ... | ... | ... |
   | ... | ... | ... | ... |

   ## Findings

   ### F1: [Title]
   ...

   ## Detected Patterns
   [Patterns found in the codebase — some may be intentional]

   ## Detected Conventions
   [Naming, file organization, and coding conventions extracted from actual code]
   ```

   **Size limits:** If the project has > 500 source files, the auditor samples representative files from each directory rather than scanning every file. It states what was sampled. For monorepos, it asks which packages to audit via AskUserQuestion (multiSelect) before scanning.

   **Quality Standards:**
   - Every finding must cite specific files or patterns as evidence
   - Never hallucinate framework-specific issues for unrecognized frameworks
   - Break findings with scope > 5 files into actionable sub-tasks
   - Prioritize findings that directly impact AI's ability to add features consistently
   - The auditor uses pre-brainstorm context to calibrate severity (vibe-coded = expected mess, inherited = look for intentional patterns)

   **Examples:** 2-3 examples covering: (a) vibe-coded React app with no component separation, (b) inherited Python project with undocumented patterns, (c) clean project with minor issues.

2. `skills/fb-init/references/audit-report-format.md` — Reference for audit findings structure

   Documents the finding schema (ID, severity, category, scope, description, suggested approach, actionable units, status). Also documents the status lifecycle: `open` → `fixed` | `intentional` | `deferred`. Intentional findings become "accepted patterns" in CLAUDE.md Conventions. Deferred findings become Known Debt.

3. `templates/audit-report.template.md` — Template with `{{PLACEHOLDER}}` tokens for the audit report

   Follows existing template conventions (Placeholder Guide table, Rules section).

**Success criteria:**
- [ ] Agent file follows all conventions (YAML frontmatter, examples, model:inherit)
- [ ] Universal checks work on a project with no recognizable framework
- [ ] Framework-specific checks only activate when framework is detected
- [ ] Large findings are broken into actionable units
- [ ] Audit report is structured and machine-readable
- [ ] Reference and template files follow existing patterns

#### Phase 2: fb:init Existing Project Branch

Modify fb:init to detect existing projects and branch into the audit flow.

**Files to modify:**

1. `skills/fb-init/SKILL.md` — Add Steps 0, 1.5, 1.7, 1.8, 1.9

   **Step 0: Auto-Detect Existing Project** (NEW — runs before current Step 1)

   Check for project signals: presence of any of `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `Gemfile`, `pom.xml`, `build.gradle`, `Makefile`, `composer.json`, OR a `src/`/`lib/`/`app/` directory, OR more than 10 non-hidden files.

   If signals detected, use AskUserQuestion:
   - header: `"Existing?"`
   - question: `"I see an existing codebase here. Should I analyze it and build a flow around it?"`
   - options: `"Yes, analyze existing project"` / `"No, start fresh (ignore codebase)"`

   If "start fresh" → proceed to current Step 1 unchanged (greenfield path).
   If "analyze existing" → skip Step 1's output format question (default to in-project), proceed to Step 1.5.

   **Conflict with project description argument (Gap 3):** If the user provided a `$ARGUMENTS` description AND the directory has an existing project, the auto-detect popup includes a third option: `"This is a new project in this directory"`. The description is preserved for both paths.

   **Tiny project shortcut (Gap 15):** If fewer than 5 source files are detected, skip the full audit. Show: "This project is small enough for a quick review instead of a full audit." Run a condensed scan and go straight to post-audit brainstorm.

   **Existing .claude/ handling (Gap 21):** If `.claude/agents/` or a Flow Builder section in CLAUDE.md already exists, use AskUserQuestion:
   - header: `"Existing flow"`
   - question: `"This project already has a Flow Builder flow. What should I do?"`
   - options: `"Start fresh (replace existing flow)"` / `"Add to existing flow"` / `"Cancel"`

   **Step 1: Choose Output Format** (MODIFIED)
   - For existing projects: skip this step, default to in-project output
   - For greenfield: unchanged

   **Step 1.5: Pre-Audit Brainstorm** (NEW — existing project path only)

   Three AskUserQuestion popups, one at a time:

   **Q1 — Origin** (header: `"Origin"`): "How did this project get to where it is?"
   - `"Vibe-coded"` — Built fast with AI, works but no real structure
   - `"Grew organically"` — Started clean, accumulated debt over time
   - `"Inherited"` — Someone else built it, you're maintaining it

   **Q2 — Domain** (header: `"About"`): "What does this project do?"
   - 3 options derived from detected signals (package.json name/description, README first paragraph, directory names). If no useful signals, use generic options: `"Web application"` / `"API or backend service"` / `"CLI or developer tool"`.

   **Q3 — Pain points** (header: `"Pain points"`, multiSelect: true): "What frustrates you most right now?"
   - `"AI breaks things"` — AI keeps introducing inconsistencies when adding features
   - `"No consistency"` — Every file does things differently
   - `"Hard to navigate"` — Can't find where things live
   - `"Specific problems"` — I know certain areas are problematic (Other captures details)

   Store answers in context for the auditor. Pass as structured context when spawning the codebase-auditor agent.

   **Step 1.7: Codebase Audit** (NEW — existing project path only)

   Spawn the `codebase-auditor` agent with:
   - Project path
   - Pre-brainstorm answers (origin, domain, pain points)
   - Detected stack/framework

   The auditor produces the audit report and saves it to `docs/audits/{date}-initial-audit.md`.

   **Monorepo handling:** If the auditor detects multiple package directories, it asks via AskUserQuestion (multiSelect) which packages to audit before proceeding.

   **Step 1.8: Post-Audit Brainstorm** (NEW — existing project path only)

   Three AskUserQuestion popups, informed by audit results:

   **Q4 — Validate findings** (header: `"Findings"`): "Here are the top issues I found. Anything surprising, wrong, or missing?"
   - Display top 5 critical/warning findings as context in the question description
   - Options: `"Looks right"` / `"Some are intentional"` / `"You're missing something"`
   - If `"Some are intentional"` → follow-up AskUserQuestion listing the top findings with multiSelect: "Which of these are intentional?" Selected findings get `status: intentional`.
   - If `"You're missing something"` → follow-up free-text to capture what was missed, then add as a manual finding.
   - Maximum 2 rounds of follow-up, then move on.

   **Q5 — Hidden patterns** (header: `"Patterns"`): "I noticed these patterns — are any of them intentional choices you want to keep?"
   - Show 2-3 patterns from the audit's "Detected Patterns" section
   - Options: `"Keep all"` / `"Some are intentional"` / `"None — all accidental"`
   - If `"Some are intentional"` → multiSelect follow-up

   **Q6 — Priority** (header: `"Priority"`): "Given what we both know now, what matters most?"
   - `"Get healthy first"` — Fix critical issues before adding features. Triage shows all issues sorted by severity.
   - `"Start features now"` — Document everything as debt, add features immediately. Triage defaults to "document all."
   - `"Focus on specific area"` — Free-text for the area. Triage filters to that area first, then shows the rest.

   **Propagation of intentional patterns (Gap 11):**
   - Findings marked `intentional` are removed from the triage fix list
   - They appear in CLAUDE.md Conventions as "Accepted Patterns" (not debt)
   - Agent instructions include them as "preserve this pattern"
   - They do NOT appear in the Known Debt section

   **Step 1.9: Triage and Fix** (NEW — existing project path only)

   Present top 5 non-intentional critical/warning issues. Below the list, offer "Show all [N] issues" to expand.

   Triage AskUserQuestion:
   - header: `"Triage"`
   - question: `"How do you want to handle these [N] issues?"`
   - options: `"Fix critical issues one by one"` / `"Document all as known debt"` / `"Pick which to fix"`

   If `"Pick which to fix"` → multiSelect AskUserQuestion with all critical/warning findings.

   **Fix flow (one at a time):**

   For each issue to fix:
   1. Present the issue: title, description, scope, suggested approach
   2. AskUserQuestion: header `"Fix"`, question `"Fix this issue?"`, options: `"Fix now"` / `"Skip — document as debt"` / `"Show affected files"`
   3. If `"Fix now"`:
      - Create a git commit checkpoint before the fix (so it's revertible)
      - Apply the fix (or the first actionable unit if the issue was broken down)
      - Present the result with AskUserQuestion: header `"Verify"`, question `"Does this fix look right?"`, options: `"Looks good"` / `"Revert this fix"` / `"Good enough, move on"`
      - If `"Revert"` → git revert the fix commit, mark as deferred
   4. After each fix (or skip), AskUserQuestion: header `"Continue?"`, question `"[N] issues remaining. Continue fixing?"`, options: `"Next issue"` / `"Done fixing — document the rest"`
   5. If bail-out → all remaining issues become `status: deferred`

   **Git strategy for fixes (Gap 17):**
   - Before the first fix, check if the project is a git repo. If not, inform the user: "I recommend initializing git before applying fixes so they can be reverted." Offer to run `git init && git add -A && git commit -m "snapshot before audit fixes"`.
   - Each fix is a separate git commit with message `audit-fix: [finding title]`
   - If the user bails mid-fix (between the apply and verification), the incomplete fix is auto-reverted
   - No branches — commits on the current branch (simplest model, user can manage branches themselves)

   **After triage/fix, update audit report:** Set status on each finding (`fixed`, `intentional`, `deferred`) and re-save the report.

   **Step 2: Interactive Brainstorm** (MODIFIED)

   For existing projects: SKIP the 6-question brainstorm. Instead, propose a roster directly based on:
   - Pre-audit brainstorm answers (origin, domain, pain points)
   - Audit findings and their categories
   - Post-audit brainstorm answers (priority, patterns)
   - Detected stack and conventions

   **Roster mapping heuristics:**
   - Every project gets: at least 1 domain expert, 1 developer, 1 reviewer (same minimum as greenfield)
   - `No test coverage` finding → suggest a QA/testing agent
   - `Inconsistent patterns` or `no separation of concerns` → suggest a code architect agent
   - `No design system` (frontend) → suggest a UI/design system agent
   - `Dependency issues` → developer agent gets dependency management responsibility
   - Project complexity determines suggested team size: < 20 files = lean (3-4), 20-100 = standard (5-7), > 100 = comprehensive (8+). User adjusts at roster approval.

   Present the proposed roster table (same format as greenfield) and proceed to Step 3 (roster approval) as normal.

   For greenfield: unchanged (full 6-question brainstorm).

   **Step 3 onwards:** Unchanged, except:
   - Step 5 (Generate Agents): agents include codebase-grounded knowledge (see Phase 3)
   - Step 6 (Generate CLAUDE.md): includes Known Debt section (see Phase 3)

2. `AGENTS.md` — Add codebase-auditor to directory tree:
   ```
   agents/workflow/
       ...
       codebase-auditor.md     # Scans existing codebases for structure and issues
   ```

**Success criteria:**
- [ ] Auto-detection triggers for projects with common signals
- [ ] Auto-detection does NOT trigger for empty/near-empty directories
- [ ] Pre-audit brainstorm asks 3 questions via AskUserQuestion
- [ ] Post-audit brainstorm validates findings and captures intentional patterns
- [ ] Triage offers fix/document/pick options
- [ ] Fixes apply one at a time with git commits and verification
- [ ] User can bail at any point — remaining issues become debt
- [ ] Roster is proposed without the 6-question brainstorm
- [ ] Greenfield path is completely unchanged

#### Phase 3: Grounded Agent Generation and Known Debt

Ensure generated agents and CLAUDE.md reflect the real codebase.

**Files to modify:**

1. `skills/fb-init/references/claude-md-patterns.md` — Add Known Debt section pattern

   After the Patterns section documentation, add:

   ```markdown
   ### Known Debt Section (Existing Projects Only)

   For flows generated from existing project onboarding, include a Known Debt section:

   - **[Debt title]**: [One-line description]. Severity: [critical/warning]. [N] files affected. See `docs/audits/[report].md`.

   Rules:
   - Only include deferred findings (status: deferred), not intentional or fixed
   - Keep entries concise — full details live in the audit report
   - This section shrinks over time as debt is paid off through work cycles
   - The compound loop can move entries to Patterns once fixed, or remove them
   ```

   Also add to the Conventions section guidance:

   ```markdown
   ### Accepted Patterns (Existing Projects Only)

   For flows generated from existing project onboarding, Conventions may include patterns the user explicitly marked as intentional during the audit:

   - **[Pattern name]**: [Description]. Intentional — preserve this pattern.

   These are NOT debt — they are deliberate choices to keep.
   ```

2. `templates/claude-md.template.md` — Add optional Known Debt and Accepted Patterns placeholders

   ```markdown
   ## Known Debt
   {{KNOWN_DEBT_ENTRIES}}

   ## Accepted Patterns
   {{ACCEPTED_PATTERN_ENTRIES}}
   ```

   With a note: "Include these sections only for flows generated from existing project onboarding. Omit entirely for greenfield projects."

3. `skills/fb-init/references/agent-format.md` — Add guidance for codebase-grounded agents

   Add a new section:

   ```markdown
   ### Agents for Existing Projects

   When generating agents for flows that went through the existing project
   onboarding, include a **Project Context** section after the role description:

   **Project Context:**

   - [3-5 bullet points of codebase-specific knowledge]
   - Example: "State management uses a custom store in `src/store/` — do not introduce Redux or Zustand"
   - Example: "CSS uses utility classes from `src/styles/utils.css` — no CSS-in-JS"
   - Example: "API calls go through `src/api/client.ts` — do not call fetch directly"

   This knowledge comes from the audit report's Detected Conventions and
   Accepted Patterns sections. Keep it concise — full audit details live in
   docs/audits/.
   ```

4. `skills/fb-init/SKILL.md` — Step 5 and Step 6 modifications

   **Step 5 (Generate Agents) — existing project path:**
   Pass to the agent-generator:
   - The approved roster (same as greenfield)
   - The audit report (Detected Conventions + Accepted Patterns sections)
   - Instruct agent-generator to include a "Project Context" section in each agent with 3-5 codebase-specific bullets derived from the audit

   **Step 6 (Generate CLAUDE.md) — existing project path:**
   - Conventions section: populated from audit's Detected Conventions + Accepted Patterns
   - Known Debt section: populated from deferred findings
   - Patterns section: starts empty (same as greenfield — grows through compound)

5. `skills/fb-init/references/compound-skill-patterns.md` — Add audit awareness

   Add a note to the Phase 1 (Capture Project Knowledge) section:

   ```markdown
   **For flows from existing project onboarding:**
   The initial audit report at `docs/audits/` provides a baseline.
   When capturing project knowledge, check if any Known Debt items
   have been addressed during the work cycle. If so, move them from
   Known Debt to Patterns (if the fix revealed a pattern worth keeping)
   or simply remove them.
   ```

**Success criteria:**
- [ ] Generated agents include Project Context with real codebase knowledge
- [ ] CLAUDE.md includes Known Debt section with deferred findings
- [ ] CLAUDE.md includes Accepted Patterns in Conventions
- [ ] Compound skill knows about audit baseline
- [ ] Greenfield generation is unchanged (no Known Debt, no Project Context)

### First Work Cycle Integration

R19 (first plan targets audit issues) and R20 (agents avoid making debt worse) are handled by:

- **R19:** The generated `project-plan` skill already reads CLAUDE.md before planning (added in previous improvements). The Known Debt section naturally surfaces remaining issues. If the user chose "get healthy first" during triage, the Known Debt section is prominent and the plan skill will prioritize it. No special mechanism needed.

- **R20:** Agents with Project Context sections know the existing patterns and debt. The review agent's quality standards include checking against Known Debt ("do not introduce more instances of known debt patterns"). This is guidance, not enforcement — the compound loop catches violations over time and strengthens instructions.

## Alternative Approaches Considered

1. **Separate command (`fb:onboard`)** — Rejected. Adds cognitive load. Users shouldn't have to know which command to use based on project state. Auto-detection is simpler (see origin: requirements doc, Key Decisions).

2. **Two-phase flow (remediation then maintenance)** — Rejected. The plan/work/review/compound loop already handles remediation. "Fix component structure" is just a work cycle. A separate remediation flow would duplicate the existing loop (see origin: requirements doc, brainstorm discussion).

3. **Generated auditor agent per project** — Rejected. The audit runs once during fb:init. It's a Flow Builder concern, not a generated-flow concern. Same pattern as flow-architect and agent-reviewer — reusable across projects.

## System-Wide Impact

### Interaction Graph

`fb:init` → (auto-detect) → `codebase-auditor` → (findings) → `fb:init` triage → (roster) → `agent-generator` → (agents with Project Context) → `agent-reviewer` → (evaluation) → CLAUDE.md generation (with Known Debt).

No new callbacks or middleware. The codebase-auditor is spawned the same way agent-generator is — as a subagent within fb:init.

### State Lifecycle Risks

- **Partial fix bail-out:** Each fix is a git commit. Bail-out between fixes leaves a clean state. Bail-out mid-fix auto-reverts. No orphaned state.
- **Audit report persistence:** Saved to `docs/audits/`. If fb:init crashes mid-flow, the audit report is already on disk and can be referenced manually.

### API Surface Parity

No new commands. `fb:init` remains the single entry point. `fb:check-agents` and `fb:add-agent` are unaffected.

## Acceptance Criteria

### Functional Requirements

- [ ] `fb:init` auto-detects existing projects based on file signals
- [ ] User can choose to analyze existing project or start fresh
- [ ] Pre-audit brainstorm asks 3 questions (origin, domain, pain points)
- [ ] Codebase auditor scans and produces structured findings
- [ ] Post-audit brainstorm validates findings and captures intentional patterns
- [ ] Triage offers fix/document/pick options
- [ ] Fixes apply one at a time with git commits and user verification
- [ ] User can bail at any point without leaving broken state
- [ ] Roster is proposed based on audit + brainstorm (no 6-question flow)
- [ ] Generated agents include Project Context from audit
- [ ] CLAUDE.md includes Known Debt section for deferred findings
- [ ] CLAUDE.md includes Accepted Patterns for intentional findings
- [ ] Greenfield path is completely unchanged
- [ ] Audit report saved to docs/audits/

### Non-Functional Requirements

- [ ] Audit completes in reasonable time for projects up to 500 source files
- [ ] Projects with no recognizable framework still get useful universal findings
- [ ] Monorepos prompt for package selection before scanning

### Quality Gates

- [ ] codebase-auditor passes fb:check-agents (static review + dry-run)
- [ ] Existing fb:init tests (greenfield path) still pass unchanged
- [ ] All AskUserQuestion calls follow established patterns (header max 12 chars, 2-4 options, etc.)

## Dependencies & Prerequisites

- Git must be available for the fix flow (commit/revert strategy)
- The codebase-auditor agent needs to be stack-aware — framework detection from config files

## Risk Analysis & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Audit produces too many findings | High | Overwhelms user | Top 5 shown first, expand option, one-fix-at-a-time |
| Audit misidentifies intentional patterns as issues | Medium | Erodes trust | Post-audit validation step catches this |
| Fix introduces new bugs | Low | Breaks codebase | Git commit per fix, revert option, user verification |
| Large refactor findings can't be fixed in one step | High | Blocks fix flow | Mandatory sub-task breakdown for scope > 5 files |
| No framework detected | Medium | Generic findings | Universal checks still useful; no hallucinated framework advice |

## Future Considerations

- **Large enterprise codebases:** Current scope targets vibe-coded and medium projects. Large codebases would need sampling strategies and potentially a multi-session audit.
- **Re-onboarding:** Running fb:init again after improvements to re-audit and update the flow. Currently handled via "existing .claude/ detected" prompt.
- **Audit diff:** After several compound cycles, re-run the auditor and diff against the initial audit to show progress.

## Sources & References

### Origin

- **Origin document:** [docs/brainstorms/2026-03-23-existing-project-onboarding-requirements.md](../brainstorms/2026-03-23-existing-project-onboarding-requirements.md) — Key decisions: single entry point (auto-detect), brainstorm sandwich, one-fix-at-a-time, codebase-auditor as FB agent, roster proposed not brainstormed.

### Internal References

- Current fb:init implementation: `skills/fb-init/SKILL.md`
- Flow architect brainstorm pattern: `agents/workflow/flow-architect.md` (AskUserQuestion conventions)
- Agent format reference: `skills/fb-init/references/agent-format.md`
- CLAUDE.md patterns: `skills/fb-init/references/claude-md-patterns.md`
- Compound skill patterns: `skills/fb-init/references/compound-skill-patterns.md`
- Architecture doc: `docs/solutions/architecture-design/flow-builder-plugin-meta-system.md`
- fb:check-agents pattern: `skills/fb-check-agents/SKILL.md` (triage flow reference)
