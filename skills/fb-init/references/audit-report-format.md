# Audit Report Format Reference

Reference for the codebase audit finding structure and status lifecycle used during existing project onboarding.

## Finding Schema

Each finding in an audit report uses this structure:

```markdown
### [FINDING-ID]: [Title]
- **Severity:** critical | warning | info
- **Category:** structure | consistency | testing | dependencies | ux | patterns
- **Scope:** [N] files affected — [file list or pattern]
- **Description:** [What's wrong and why it matters]
- **Suggested approach:** [How to fix it, at a high level]
- **Actionable units:** [If scope > 5 files, list 3-5 sub-tasks of 3-5 files each]
- **Status:** open | fixed | intentional | deferred
```

## Finding ID Format

IDs are sequential within a single audit report: `F1`, `F2`, `F3`, etc.

## Severity Levels

| Level | Meaning | AI Impact |
|-------|---------|-----------|
| `critical` | Directly prevents reliable AI-assisted development | AI will produce inconsistent or broken code |
| `warning` | Increases risk of AI mistakes | AI may drift from existing patterns |
| `info` | Nice to fix but low impact | Minimal effect on AI reliability |

## Categories

| Category | What it covers |
|----------|---------------|
| `structure` | File organization, directory layout, module boundaries |
| `consistency` | Mixed patterns, naming drift, style inconsistencies |
| `testing` | Test coverage, test framework, missing tests |
| `dependencies` | Outdated, unused, conflicting, or duplicate dependencies |
| `ux` | Accessibility, responsive design, UI consistency (frontend only) |
| `patterns` | Architectural patterns, design patterns, anti-patterns |

## Status Lifecycle

```
open ──┬── fixed        (fix applied and verified during triage)
       ├── intentional  (user marked as intentional during post-audit brainstorm)
       └── deferred     (user chose to document as debt, or bailed out of fixing)
```

### How Status Flows Downstream

| Status | CLAUDE.md | Agent Instructions | Known Debt |
|--------|-----------|-------------------|------------|
| `fixed` | Not included | Not included (issue resolved) | Not included |
| `intentional` | Conventions → "Accepted Patterns" | "Preserve this pattern" in Project Context | NOT included |
| `deferred` | Known Debt section | "Known issue — avoid making worse" in Project Context | Included |

## Actionable Units

Findings with scope > 5 files MUST be broken into actionable units:

```markdown
- **Actionable units:**
  1. Extract header component from Dashboard.jsx and Settings.jsx (2 files)
  2. Extract sidebar navigation from Layout.jsx and MainView.jsx (2 files)
  3. Extract API call logic from UserProfile.jsx, OrderList.jsx, ProductGrid.jsx (3 files)
```

Each unit should:
- Touch no more than 3-5 files
- Be independently fixable and verifiable
- Have a clear, descriptive title
- Result in a working codebase after application

## Report Sections

### Findings
The prioritized list of issues. Each uses the finding schema above.

### Detected Patterns
Patterns found in the codebase that MAY be intentional. Listed for user validation in the post-audit brainstorm. Not pre-classified as issues.

### Detected Conventions
Naming, organization, and coding conventions actually in use. These feed directly into agent generation (Project Context section) and CLAUDE.md Conventions.

## Report Placement

Save initial audit reports to `docs/audits/{date}-initial-audit.md` in the target project.
