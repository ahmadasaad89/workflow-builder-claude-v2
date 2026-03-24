---
name: fb:init
description: Generate a project-specific AI workflow with specialized agents. Use for new projects or existing codebases that need a custom compound engineering flow with domain experts and process agents.
argument-hint: "[project description]"
disable-model-invocation: true
---

# Flow Builder: Initialize Project Flow

Generate a complete, project-specific AI workflow. For new projects, interactively discovers what agents your project needs. For existing codebases, audits the project first, then generates a flow grounded in the real codebase.

## Project Description

<project_description> $ARGUMENTS </project_description>

**If the project description above is empty AND no existing project is detected in Step 0, ask the user:** "What project would you like to create a flow for? Describe the project, its domain, and what you're trying to build."

## Workflow

### Step 0: Auto-Detect Existing Project

Before anything else, check if the current directory contains an existing project.

**Detection signals:** Look for any of these:
- Config files: `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `Gemfile`, `pom.xml`, `build.gradle`, `Makefile`, `composer.json`
- Source directories: `src/`, `lib/`, `app/`
- OR more than 10 non-hidden files in the current directory

**If signals detected**, use `AskUserQuestion`:
- header: `"Existing?"`
- question: `"I see an existing codebase here. Should I analyze it and build a flow around it?"`
- options:
  - `"Yes, analyze existing project"` — Audit the codebase, then generate a flow grounded in it
  - `"No, start fresh"` — Ignore the existing codebase and create a greenfield flow

**If the user provided a `$ARGUMENTS` description AND signals are detected**, add a third option:
  - `"This is a new project in this directory"` — The codebase is unrelated; treat as greenfield

**If "start fresh" or "new project"** → proceed to Step 1 (greenfield path).
**If "analyze existing"** → set `mode = existing`, default output format to in-project, proceed to Step 0.1.
**If no signals detected** → proceed to Step 1 (greenfield path).

**Step 0.1: Check for Existing Flow**

If `.claude/agents/` exists OR CLAUDE.md contains a `## Flow Builder:` section, use `AskUserQuestion`:
- header: `"Existing flow"`
- question: `"This project already has a Flow Builder flow. What should I do?"`
- options:
  - `"Start fresh (replace existing flow)"` — Remove old flow artifacts and regenerate
  - `"Add to existing flow"` — Keep existing agents, add new ones based on audit
  - `"Cancel"` — Abort

If `"Cancel"` → stop. Otherwise proceed to Step 1.5.

**Step 0.2: Tiny Project Shortcut**

Count source files (excluding node_modules, .git, vendor, __pycache__, build, dist). If fewer than 5 source files, skip the full audit:
- Show: "This project is small enough for a quick review instead of a full audit."
- Run a condensed scan (stack detection + convention extraction only, no findings)
- Skip Steps 1.7 and 1.9. Proceed directly to Step 1.8 (post-audit brainstorm) with minimal findings.

### Step 1: Choose Output Format (greenfield only)

**Skip this step if `mode = existing`** — existing projects default to in-project output format. The target path is the current directory.

For greenfield projects, use `AskUserQuestion`:

**Question:** "Where should the generated flow live?"

**Options:**
1. **Standalone plugin (Recommended)** — A complete plugin directory you can install anywhere via `claude /plugin install <path>`
2. **In-project** — Files placed directly in your project's `.claude/` directory

Then ask for the target path:
- For standalone: "Where should I create the plugin directory?" (default: current directory + project slug)
- For in-project: "What's the path to your project?" (default: current directory)

### Step 1.5: Pre-Audit Brainstorm (existing projects only)

**Skip this step if `mode != existing`.**

CRITICAL: Every question MUST use the `AskUserQuestion` tool. Do NOT print questions as plain text.

Ask these 3 questions in order, one at a time:

**Q1 — Origin** (header: `"Origin"`): "How did this project get to where it is?"
- `"Vibe-coded"` — Built fast with AI, works but no real structure
- `"Grew organically"` — Started clean, accumulated debt over time
- `"Inherited"` — Someone else built it, you're maintaining it

**Q2 — Domain** (header: `"About"`): "What does this project do?"
- 3 options derived from detected signals (package.json name/description, README first paragraph, directory names)
- If no useful signals, use: `"Web application"` / `"API or backend service"` / `"CLI or developer tool"`

**Q3 — Pain points** (header: `"Pain points"`, multiSelect: true): "What frustrates you most right now?"
- `"AI breaks things"` — AI keeps introducing inconsistencies when adding features
- `"No consistency"` — Every file does things differently
- `"Hard to navigate"` — Can't find where things live
- `"Specific problems"` — I know certain areas are problematic

Store all answers as structured context for the codebase-auditor agent.

### Step 1.7: Codebase Audit (existing projects only)

**Skip this step if `mode != existing`.**

Spawn the **codebase-auditor** agent with:
- The project path (current directory)
- Pre-brainstorm answers from Step 1.5 (origin, domain, pain points)
- Detected stack/framework from Step 0

The auditor scans the codebase and produces a structured audit report saved to `docs/audits/{date}-initial-audit.md`. See [audit-report-format.md](./references/audit-report-format.md) for the finding schema.

Do NOT spawn as a background agent — the audit must complete before proceeding.

### Step 1.8: Post-Audit Brainstorm (existing projects only)

**Skip this step if `mode != existing`.**

CRITICAL: Every question MUST use the `AskUserQuestion` tool. Do NOT print questions as plain text.

Ask these questions, informed by audit results:

**Q4 — Validate findings** (header: `"Findings"`): "Here are the top issues I found. Anything surprising, wrong, or missing?"
- Display top 5 critical/warning findings as context in the question description
- Options: `"Looks right"` / `"Some are intentional"` / `"You're missing something"`
- If `"Some are intentional"` → follow-up AskUserQuestion listing the findings with multiSelect: "Which of these are intentional?" Mark selected findings as `status: intentional`.
- If `"You're missing something"` → follow-up free-text to capture what was missed. Add as a manual finding.
- Maximum 2 rounds of follow-up, then move on.

**Q5 — Hidden patterns** (header: `"Patterns"`): "I noticed these patterns — are any of them intentional choices you want to keep?"
- Show 2-3 patterns from the audit's "Detected Patterns" section
- Options: `"Keep all"` / `"Some are intentional"` / `"None — all accidental"`
- If `"Some are intentional"` → multiSelect follow-up to identify which to keep

**Q6 — Priority** (header: `"Priority"`): "Given what we both know now, what matters most?"
- `"Get healthy first"` — Fix critical issues before adding features
- `"Start features now"` — Document everything as debt, start building immediately
- `"Focus on specific area"` — Free-text for the area to focus on

**Propagation rules:**
- Findings marked `intentional` → removed from triage list, become "Accepted Patterns" in CLAUDE.md Conventions, included in agent Project Context as "preserve this pattern"
- Findings remaining `open` → proceed to triage
- Priority answer affects triage behavior (see Step 1.9)

### Step 1.9: Triage and Fix (existing projects only)

**Skip this step if `mode != existing`.**
**Skip this step if Q6 answer was "Start features now"** — mark all open findings as `status: deferred` and proceed to Step 2.

Present top 5 non-intentional critical/warning issues. Below them, offer: "Show all [N] issues" to expand the full list.

Use `AskUserQuestion`:
- header: `"Triage"`
- question: `"How do you want to handle these [N] issues?"`
- options:
  - `"Fix critical issues one by one"` — Walk through each, fix with verification
  - `"Document all as known debt"` — Capture everything, fix later through work cycles
  - `"Pick which to fix"` — Choose specific issues to fix now

If `"Pick which to fix"` → multiSelect AskUserQuestion with all critical/warning findings. Selected → fix flow. Unselected → `status: deferred`.

If `"Document all"` → mark all as `status: deferred`, proceed to Step 2.

**Fix flow (one at a time):**

**Git safety:** Before the first fix, check if the project is a git repo. If not, use `AskUserQuestion`:
- header: `"Git"`
- question: `"I recommend initializing git before fixes so they can be reverted. Initialize now?"`
- options: `"Yes, init git"` / `"No, proceed without git"`

If yes → run `git init && git add -A && git commit -m "snapshot before audit fixes"`.

**For each issue to fix:**
1. Present the issue: finding ID, title, description, scope, suggested approach
2. `AskUserQuestion`: header `"Fix"`, question `"Fix [FINDING-ID]: [title]?"`, options:
   - `"Fix now"` — Apply the fix
   - `"Skip — document as debt"` — Mark as deferred, move to next
   - `"Show affected files"` — Display file list, then re-ask
3. If `"Fix now"`:
   - If git is available, create a checkpoint commit before the fix
   - Apply the fix (or first actionable unit for large findings)
   - `AskUserQuestion`: header `"Verify"`, question `"Does this fix look right?"`, options:
     - `"Looks good"` — Commit as `audit-fix: [finding title]`, mark `status: fixed`
     - `"Revert this fix"` — Revert the changes, mark `status: deferred`
     - `"Good enough, move on"` — Commit, mark `status: fixed`
4. After each fix/skip: `AskUserQuestion`: header `"Continue?"`, question `"[N] issues remaining. Continue?"`, options:
   - `"Next issue"` — Continue to next finding
   - `"Done fixing — document the rest"` — Mark remaining as `status: deferred`

After all fixes/skips, update the audit report with final statuses and re-save.

### Step 2: Interactive Brainstorm / Roster Proposal

**For greenfield projects (`mode != existing`):**

IMPORTANT: This is a conversation with the user, NOT a single-shot generation. Every question MUST use the `AskUserQuestion` tool to create a clickable popup with selectable options.

Run the brainstorm directly (do NOT spawn as a background subagent — this requires live user interaction):

**Ask these questions in order, one at a time. Each uses AskUserQuestion with `header`, `question`, `options` (2-4 with label + description), and `multiSelect`.**

1. **Domain** — Call `AskUserQuestion` with header `"Domain"`, question about project domain, 3 options derived from the project description. Wait for answer.
2. **Goal** — Call `AskUserQuestion` with header `"Goal"`, question about primary goal, 3 options based on domain answer. Wait for answer.
3. **Users** — Call `AskUserQuestion` with header `"Users"`, question about target users, 3 options based on domain + goal. Wait for answer.
4. **Stack** — Call `AskUserQuestion` with header `"Stack"`, question about technical stack, 3 appropriate options. Wait for answer.
5. **Needs** — Call `AskUserQuestion` with header `"Needs"`, multiSelect: true, 3-4 domain-specific concerns. Wait for answer.
6. **Team size** — Call `AskUserQuestion` with header `"Team size"`, options: Lean (3-4) / Standard (5-7) / Comprehensive (8+). Wait for answer.

After all 6 answers are collected, design the agent roster and present it as a summary table. Then call `AskUserQuestion` with header `"Roster"` to ask for approval before proceeding.

Do NOT skip questions. Do NOT print questions as plain text — always use the AskUserQuestion tool.

**For existing projects (`mode = existing`):**

SKIP the 6-question brainstorm. Instead, propose a roster directly based on:
- Pre-audit brainstorm answers (origin, domain, pain points)
- Audit findings and their categories
- Post-audit brainstorm answers (priority, accepted patterns)
- Detected stack and conventions from the audit report

**Roster mapping heuristics:**
- Every project gets at least: 1 domain expert, 1 developer, 1 reviewer (same minimum as greenfield)
- `No test coverage` finding → suggest a QA/testing agent
- `Inconsistent patterns` or `no separation of concerns` → suggest a code architect agent
- `No design system` (frontend) → suggest a UI/design system agent
- `Dependency issues` → developer agent gets dependency management responsibility
- Team size inferred from project complexity: < 20 files = lean (3-4), 20-100 = standard (5-7), > 100 = comprehensive (8+)

Present the proposed roster table (same format as greenfield) and proceed to Step 3.

### Step 3: Review Roster

After the flow architect produces a roster, present it to the user for approval.

Display the roster in a readable format:

```
Proposed Agent Roster for: [Project Name]

| Agent | Category | Key Responsibility |
|-------|----------|--------------------|
| [name] | [category] | [one-line description] |
| ...   | ...      | ...                |

Workflow:
- Plan: [agents involved]
- Work: [agents involved]
- Review: [agents involved]
- Compound: [agents involved]
```

Ask: "Does this roster look right? You can approve, add/remove agents, or adjust roles."

Do not proceed until the user explicitly approves the roster.

### Step 4: Scaffold Structure

Load the `fb-scaffold` skill for folder structure patterns.

Based on the output format chosen in Step 1:
- **Standalone**: Create the plugin directory structure with `.claude-plugin/plugin.json`
- **In-project**: Create `.claude/agents/` and `.claude/skills/` directories

Handle conflicts per the scaffold skill's conflict resolution rules.

Create the directory structure but do not create agent/skill files yet — that happens in the next steps.

### Step 5: Generate Agent Files

Spawn the **agent-generator** agent to produce agent instruction files for each agent in the approved roster.

Pass to the agent-generator:
- The approved roster document
- The target directory path
- The output format (standalone or in-project)
- The agent template from [agent-format.md](./references/agent-format.md)

**For existing projects (`mode = existing`), also pass:**
- The audit report's Detected Conventions and Accepted Patterns sections
- Instruct agent-generator to include a **Project Context** section in each agent with 3-5 codebase-specific bullets derived from the audit (see [agent-format.md](./references/agent-format.md) "Agents for Existing Projects" section)

The agent-generator writes each agent file to the appropriate location:
- Standalone: `agents/{category}/{agent-name}.md`
- In-project: `.claude/agents/{agent-name}.md`

### Step 5.5: Evaluate Generated Agents

Run the three-gate evaluation pipeline on all generated agents before proceeding.

1. **Static review** — Run the agent-reviewer on all agents: check format compliance, content quality, cross-agent consistency, and best practices
2. **Present P1/P2 issues** — If any critical (P1) or important (P2) issues found, use `AskUserQuestion`:
   - header: `"Review"`
   - question: `"Agent review found [N] issues. How to proceed?"`
   - options: `Auto-fix and continue` / `Show details` / `Accept as-is`
3. **Dry-run simulation** — For each agent, generate a domain-specific sample task, simulate the agent's response, and evaluate the output quality
4. **Present results and approve** — Use `AskUserQuestion`:
   - header: `"Approve"`
   - question: `"[N] agents passed, [M] need work. Approve?"`
   - options: `Approve all passing` / `Approve with fixes` / `Review individually` / `Reject`
5. **Save evaluation reports** — Write results to `docs/evaluations/[agent-name]-eval.md`

Only proceed to Step 6 after the user has approved the agents. No agent should be wired into the workflow without passing through this gate.

### Step 6: Generate CLAUDE.md

Using the CLAUDE.md template patterns from [claude-md-patterns.md](./references/claude-md-patterns.md), generate a CLAUDE.md that:

1. Describes the project context (domain, stack, users)
2. Lists all agents with their roles
3. Defines the workflow — which agents participate in each phase (plan/work/review/compound)
4. Sets project conventions based on the stack and domain
5. References agents by role name, not file path

**For existing projects (`mode = existing`), also include:**
- **Conventions section:** Populated from the audit's Detected Conventions + Accepted Patterns (patterns the user marked as intentional)
- **Known Debt section:** Populated from deferred findings (see [claude-md-patterns.md](./references/claude-md-patterns.md) "Known Debt Section" guidance). Only include findings with `status: deferred`.
- **Patterns section:** Starts empty (same as greenfield — grows through compound loop)

For standalone output: Create a new CLAUDE.md at the plugin root.
For in-project output: Append a `## Flow Builder: [Project Name]` section to the existing CLAUDE.md.

### Step 7: Generate Phase Skills

Create four skills for the project's compound engineering loop:

1. **project-plan** — Orchestrates the plan phase with the roster's planning agents. Must include:
   - A "Step 0: Review Prior Learnings" that reads CLAUDE.md Patterns and checks docs/solutions/ before planning
   - A "Conflict Resolution" section: domain expert wins on domain questions, process/UX agent wins on interaction design and workflow
2. **project-work** — Orchestrates the work phase with development agents
3. **project-review** — Orchestrates the review phase with review agents
4. **project-compound** — Captures project knowledge AND improves agent instructions

**CRITICAL — Skill file structure:** Each skill MUST be a directory containing a `SKILL.md` file, NOT a flat `.md` file. Claude Code only discovers skills at `skills/<name>/SKILL.md`. A flat file like `skills/project-plan.md` will NOT be found.

Correct:
```
skills/project-plan/SKILL.md     ✅
skills/project-work/SKILL.md     ✅
```

Wrong:
```
skills/project-plan.md           ❌ (will not be discovered)
```

Each skill should:
- Live at `skills/<skill-name>/SKILL.md` (standalone) or `.claude/skills/<skill-name>/SKILL.md` (in-project)
- Reference the project's specific agents by role name
- Follow the skill template from [plugin-structure.md](./references/plugin-structure.md)
- Include project-specific context and conventions
- Use `disable-model-invocation: true` (they have side effects)

**For project-compound specifically:** Follow the patterns in [compound-skill-patterns.md](./references/compound-skill-patterns.md). The generated compound skill must be self-contained — it does not depend on the Flow Builder plugin being installed. It handles two phases: (1) capture project domain knowledge (automatic), (2) evaluate and improve agent instructions (requires human approval via AskUserQuestion).

### Step 8: Save Roster & Summarize

1. Save the final roster to `docs/rosters/{project-slug}-roster.md`
2. Present a summary of everything created:

```
Flow created successfully!

Output: [standalone plugin / in-project] at [path]

Created:
- [N] agent files
- [N] skill files
- 1 CLAUDE.md
- 1 roster document

Agents:
| Name | Category | File |
|------|----------|------|
| ... | ... | ... |

Next steps:
- For standalone: Install with `claude /plugin install [path]`
- For in-project: Flow is ready to use immediately
- Try: /project-plan [describe a feature]
- Add more agents: /fb:add-agent [description]
```

## Success Criteria

### Greenfield Projects
- [ ] Project description captured
- [ ] Output format chosen and target path set
- [ ] Interactive brainstorm completed (6 questions)
- [ ] Roster approved by user
- [ ] Folder structure created without conflicts
- [ ] All agent files generated with valid format
- [ ] CLAUDE.md generated with workflow wiring
- [ ] Four phase skills generated
- [ ] Roster saved to docs/rosters/
- [ ] Summary presented with next steps

### Existing Projects (additional)
- [ ] Existing project auto-detected
- [ ] Pre-audit brainstorm completed (3 questions)
- [ ] Codebase audit completed and report saved to docs/audits/
- [ ] Post-audit brainstorm validated findings
- [ ] Triage completed (fix/document/pick)
- [ ] Fixes applied one at a time with verification (if chosen)
- [ ] Roster proposed based on audit + brainstorm (no 6-question flow)
- [ ] Generated agents include Project Context from audit
- [ ] CLAUDE.md includes Known Debt section (deferred findings)
- [ ] CLAUDE.md Conventions includes Accepted Patterns (intentional findings)
