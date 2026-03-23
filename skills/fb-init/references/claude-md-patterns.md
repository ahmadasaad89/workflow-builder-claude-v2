# CLAUDE.md Generation Patterns

Reference for generating CLAUDE.md files that wire agents into a coherent project workflow.

## Purpose

The CLAUDE.md is the central instruction file that:
- Provides project context to all agents
- Maps agents to their roles in the compound loop
- Defines project conventions and patterns
- Is read by Claude at the start of every session

## Structure

```markdown
# [Project Name]

[One paragraph project description]

## Project Context

- **Domain:** [Domain description]
- **Stack:** [Technical stack]
- **Target Users:** [Who uses this]

## Agent Roster

| Agent | Role | When to Consult |
|-------|------|-----------------|
| [Name] | [Category: description] | [When this agent should be involved] |

## Workflow

### Plan Phase
[Which agents participate and what each contributes to planning]

### Work Phase
[Which agents participate and what each does during implementation]

### Review Phase
[Which agents review and what each checks for]

### Compound Phase
[How learnings are captured and instructions updated]

## Commands

- `/project-plan [feature]` — [What it does]
- `/project-work [plan]` — [What it does]
- `/project-review [PR]` — [What it does]
- `/project-compound` — [What it does]

## Conventions

[Project-specific conventions based on domain and stack]

## Patterns

[Documented patterns to follow, updated over time]
```

## Writing Guidelines

### Project Context Section
- Be specific about the domain — "Czech linguistics and language pedagogy" not "education"
- List the actual stack with versions if known
- Describe target users with enough context for agents to make good decisions

### Agent Roster Table
- List every agent with a one-line description
- "When to Consult" column helps Claude know when to involve each agent
- Use role names consistently throughout the document

### Workflow Section
- Every agent must appear in at least one phase
- Specify what each agent contributes (not just that they participate)
- Plan phase: usually domain expert + PM lead. Must check CLAUDE.md Patterns and docs/solutions/ before planning. Include conflict resolution: domain expert wins on domain questions, process/UX agent wins on interaction design
- Work phase: developer lead, domain expert consulted
- Review phase: QA + domain expert + specialized reviewers
- Compound phase: PO or equivalent captures project knowledge and evaluates agent performance. The `/project-compound` skill handles both — see `compound-skill-patterns.md` for the generation pattern

### Conventions Section
- Derive from the technical stack (e.g., Rails conventions for Rails projects)
- Include naming conventions, file organization, testing approach
- Keep it practical — things agents need to know to write good code

### Accepted Patterns (Existing Projects Only)

For flows generated from existing project onboarding, Conventions may include patterns the user explicitly marked as intentional during the audit:

```markdown
### Accepted Patterns

- **[Pattern name]**: [Description]. Intentional — preserve this pattern.
```

These are NOT debt — they are deliberate choices to keep. Agents should respect and preserve them.

### Known Debt Section (Existing Projects Only)

For flows generated from existing project onboarding, include a Known Debt section after Conventions:

```markdown
## Known Debt

- **[Debt title]**: [One-line description]. Severity: [critical/warning]. [N] files affected. See `docs/audits/[report].md`.
```

Rules:
- Only include deferred findings (`status: deferred`), not intentional or fixed
- Keep entries concise — full details live in the audit report
- This section shrinks over time as debt is paid off through work cycles
- The compound loop can move entries to Patterns once fixed, or remove them
- Omit this section entirely for greenfield projects

### Patterns Section
- Start empty or with basic patterns
- This section grows over time through the compound step (`/project-compound`)
- Format: pattern name, when to use, example
- The compound loop adds entries here when lessons are significant enough to affect daily workflow

## Appending to Existing CLAUDE.md

When adding to a project that already has a CLAUDE.md:

```markdown
[Existing CLAUDE.md content unchanged]

## Flow Builder: [Project Name]

[All the sections above, nested under this header]
```

Rules:
- Never modify existing content
- Use a clear section header with the project name
- If a Flow Builder section already exists, ask before updating
