# Compound Skill Generation Patterns

Reference for generating the `/project-compound` skill that handles both project knowledge capture and agent self-improvement in a single command.

## Purpose

The generated `/project-compound` skill is the compound step of the plan-work-review-compound loop. It runs after each work cycle and does two things:

1. **Captures project knowledge** — Domain patterns, coding conventions, architectural decisions
2. **Improves agent instructions** — Evaluates how agents performed, proposes changes to their .md files

Both happen in one command. Project knowledge is captured automatically (low risk). Agent instruction changes require human approval (high risk).

## Generated Skill Structure

```markdown
---
name: project-compound
description: Capture lessons learned and improve agent instructions after a work cycle. Run after each plan-work-review cycle.
argument-hint: "[optional context about the work cycle]"
disable-model-invocation: true
---

# Compound: [Project Name]

Run the compound step after completing a plan-work-review cycle. This captures what you learned about the project AND evaluates how agents performed, proposing improvements.

## Work Cycle Context

<cycle_context> $ARGUMENTS </cycle_context>

**If empty, examine the most recent work cycle from git history.**

## Phase 1: Capture Project Knowledge

Gather learnings about the project domain, not about agent quality.

1. **Review what was built** — Read recent git history (commits, diffs) to understand what the work cycle produced
2. **Identify project patterns** — Look for:
   - Domain conventions that emerged (e.g., "Czech diacritics need explicit validation")
   - Coding patterns worth repeating (e.g., "spaced repetition uses exponential backoff")
   - Architectural decisions made during the cycle
   - Gotchas or edge cases discovered
3. **Update CLAUDE.md Patterns section** — Add patterns that meet the promotion criteria:

   **Promotion criteria:**
   - P1 issue that recurred across 2+ cycles → Always promote to CLAUDE.md Patterns
   - P2 issue that caused rework or agent confusion → Promote
   - P3 issue or single-occurrence P2 → Document in docs/solutions/ only
   - If CLAUDE.md Patterns section exceeds 12 entries, audit and consolidate before adding more

   ```markdown
   ## Patterns
   - **[Pattern name]**: [One-line description]
   ```
   **For flows from existing project onboarding:**
   The initial audit report at `docs/audits/` provides a baseline. When capturing project knowledge, check if any Known Debt items in CLAUDE.md have been addressed during the work cycle. If so, remove them from Known Debt. If the fix revealed a pattern worth keeping, add it to Patterns.

4. **Document in docs/solutions/** — For non-trivial learnings, create a structured document:
   ```markdown
   ---
   title: [Pattern Name]
   category: [domain-patterns|workflow-patterns|coding-patterns]
   date: [YYYY-MM-DD]
   tags: [relevant, tags]
   ---

   # [Pattern Name]

   ## Context
   [When this applies]

   ## Pattern
   [What to do]

   ## Evidence
   [What demonstrated this]
   ```

## Phase 2: Evaluate Agent Performance

Assess how each agent performed during the work cycle.

1. **Gather evidence** — For each agent that participated:
   - Did the agent's output follow its defined format?
   - Was the output used as-is, or did the user significantly rewrite it?
   - Were there recurring corrections?
   - Did the agent stay within its defined responsibilities?

2. **Filter signal from noise** — Apply significance thresholds:
   - **P1 (Update now)**: Pattern observed 3+ times, or caused a workflow failure
   - **P2 (Worth tracking)**: Pattern observed 2 times, or user explicitly corrected
   - **P3 (Note only)**: Single occurrence, may be situational
   - **Noise (Skip)**: Trivial style differences, one-time edge cases

3. **Propose improvements** — For each P1/P2 finding:
   - Which agent file to change
   - What section to modify (responsibilities, output format, quality standards, examples)
   - The specific change (add, update, or remove text)
   - Evidence from the work cycle

4. **Present for approval** — Use `AskUserQuestion`:
   - header: "Compound"
   - question: "[N] project patterns captured. [M] agent improvements proposed ([X] P1, [Y] P2). Apply agent changes?"
   - options: "Apply all" / "Apply P1 only" / "Review individually" / "Skip agent changes"

5. **Apply approved changes** — For each approved change:
   - Read the target agent file
   - Record the "before" snapshot of the section being modified
   - Apply the edit
   - Record the "after" snapshot

6. **Save improvement report** — Write to `docs/evaluations/improvement-[date].md`:
   ```markdown
   # Improvement Report: [cycle reference]

   ## Project Patterns Captured
   - [pattern 1]
   - [pattern 2]

   ## Agent Changes Applied
   | Agent | Section | Change | Before | After |
   |-------|---------|--------|--------|-------|
   | [name] | [section] | [description] | [old text] | [new text] |

   ## Agent Changes Skipped
   - [skipped proposal and reason]
   ```

## Phase 3: Summary

Show what happened:

```
Compound complete for: [project name]

Project knowledge:
- Patterns added to CLAUDE.md: [count]
- Lessons documented in docs/solutions/: [count]

Agent improvements:
- Proposed: [count] ([X] P1, [Y] P2)
- Applied: [count]
- Files modified: [list]

Report: docs/evaluations/improvement-[date].md
```
```

## Key Rules for Generation

- The compound skill must be **self-contained** — it does not depend on the Flow Builder plugin being installed
- Phase 1 (project knowledge) runs without requiring approval
- Phase 2 (agent changes) always requires human approval via AskUserQuestion
- The skill references agents by role name, not file path
- Evidence must come from the current project (git history, evaluation reports, agent files)
- Use the project's specific agent names and domain context, not generic placeholders
- Signal filtering thresholds (P1/P2/P3) are embedded in the skill, not in a separate agent

## Tailoring by Project

When generating the compound skill, customize:

- **Domain-specific pattern categories** — Use categories relevant to the project (e.g., `czech-linguistics/` for a language app, `api-design/` for a REST API project)
- **Agent names** — Reference the actual roster agents by role name
- **Evidence sources** — Mention where work artifacts live in this specific project
- **Quality criteria** — Use the project's specific quality standards from the agent files
