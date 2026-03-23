# Agent File Format Reference

Reference for the agent instruction file format used when generating agents for project flows.

## Required Structure

Every agent file must follow this structure:

```markdown
---
name: agent-slug-name
description: "What this agent does AND when to use it."
model: inherit
---

<examples>
<example>
Context: [Scenario description]
user: "[User message]"
assistant: "[Agent response]"
<commentary>[Why this is the right response]</commentary>
</example>
[2-3 examples total]
</examples>

[Role description paragraph]

**Core Responsibilities:**

1. **[Title]**
   - [Detail]

[Additional responsibilities]

**Working with Other Agents:**

[Interaction instructions using role names]

**Output Format:**

[Expected output structure]

**Quality Standards:**

- [Standard 1]
- [Standard 2]
```

## YAML Frontmatter Rules

| Field | Required | Value |
|-------|----------|-------|
| `name` | Yes | Kebab-case, matches filename without `.md` |
| `description` | Yes | What it does + when to use it (for auto-discovery) |
| `model` | Yes | Always `inherit` for generated agents |

## Examples Block Rules

- Include exactly 2-3 examples
- Each example needs: Context, user message, assistant response, commentary
- Examples must be realistic for the project domain
- Show the agent's core value proposition in action

## Category-Specific Guidelines

### Domain Expert Agents
- Role description should assert expertise: "You are an expert in..."
- Emphasize accuracy and authoritative knowledge
- Include domain-specific terminology standards
- Quality standards should reference domain accuracy

### Process Agents (PM, PO, QA)
- Role description should focus on process management
- Include checklists and workflow steps
- Quality standards should reference completeness and thoroughness
- Output format should be structured (tables, checklists)

### Development Agents
- Role description should focus on implementation patterns
- Reference the project's technical stack
- Include testing expectations
- Quality standards should reference code quality and conventions

### Review Agents
- Role description should focus on quality criteria
- Include what to look for and common mistakes
- Prioritize findings (P1/P2/P3)
- Output format should be a prioritized findings list

## Agents for Existing Projects

When generating agents for flows that went through the existing project onboarding (codebase audit), include a **Project Context** section after the role description paragraph:

```markdown
[Role description paragraph]

**Project Context:**

- [3-5 bullet points of codebase-specific knowledge]
```

This section contains real knowledge extracted from the audit report's Detected Conventions and Accepted Patterns. Examples:

- "State management uses a custom store in `src/store/` — do not introduce Redux or Zustand"
- "CSS uses utility classes from `src/styles/utils.css` — no CSS-in-JS"
- "API calls go through `src/api/client.ts` — do not call fetch directly"
- "The project uses a flat component structure in `src/components/` — preserve this organization"

Rules for Project Context:
- Keep it concise — 3-5 bullets maximum
- Reference real file paths from the audit
- Include both "do this" and "don't do that" guidance
- Only include conventions the audit actually detected — do not invent
- Full audit details live in `docs/audits/` — agent instructions should be practical summaries
- Omit this section entirely for greenfield projects

## Cross-Reference Rules

- Reference other agents by role name: "Consult the Czech Language Expert"
- Never use file paths in agent instructions
- Define clear handoff points: "After implementation, hand off to the QA Engineer for testing"
- Specify what information to pass between agents
