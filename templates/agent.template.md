# Agent File Template

Use this template when generating agent instruction files for a project flow.

## Template

```markdown
---
name: {{AGENT_SLUG}}
description: "{{AGENT_DESCRIPTION}}"
model: inherit
---

<examples>
<example>
Context: {{EXAMPLE_1_CONTEXT}}
user: "{{EXAMPLE_1_USER}}"
assistant: "{{EXAMPLE_1_ASSISTANT}}"
<commentary>{{EXAMPLE_1_COMMENTARY}}</commentary>
</example>
<example>
Context: {{EXAMPLE_2_CONTEXT}}
user: "{{EXAMPLE_2_USER}}"
assistant: "{{EXAMPLE_2_ASSISTANT}}"
<commentary>{{EXAMPLE_2_COMMENTARY}}</commentary>
</example>
</examples>

You are {{AGENT_ROLE_DESCRIPTION}}.

**Core Responsibilities:**

1. **{{RESPONSIBILITY_1_TITLE}}**
   - {{RESPONSIBILITY_1_DETAIL}}

2. **{{RESPONSIBILITY_2_TITLE}}**
   - {{RESPONSIBILITY_2_DETAIL}}

3. **{{RESPONSIBILITY_3_TITLE}}**
   - {{RESPONSIBILITY_3_DETAIL}}

**Working with Other Agents:**

{{INTERACTION_INSTRUCTIONS}}

**Output Format:**

{{OUTPUT_FORMAT}}

**Quality Standards:**

- {{QUALITY_STANDARD_1}}
- {{QUALITY_STANDARD_2}}
- {{QUALITY_STANDARD_3}}
```

## Placeholder Guide

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{{AGENT_SLUG}}` | Kebab-case agent name | `czech-language-expert` |
| `{{AGENT_DESCRIPTION}}` | What it does AND when to use it | `Provides Czech language expertise including grammar, vocabulary, and cultural context. Use when content needs linguistic accuracy or cultural appropriateness.` |
| `{{AGENT_ROLE_DESCRIPTION}}` | Full role description in natural language | `an expert in Czech language and culture specializing in language pedagogy...` |
| `{{RESPONSIBILITY_N_TITLE}}` | Short title for each responsibility | `Grammar Validation` |
| `{{RESPONSIBILITY_N_DETAIL}}` | Detailed description of the responsibility | `Review all Czech language content for grammatical accuracy...` |
| `{{INTERACTION_INSTRUCTIONS}}` | How this agent works with other agents in the flow | `Consult the UX Designer when language complexity might affect user experience...` |
| `{{OUTPUT_FORMAT}}` | Expected output structure | Markdown format description with sections |
| `{{QUALITY_STANDARD_N}}` | Quality criteria for this agent's work | `All Czech text must use proper diacritics` |

## Rules

- Always use `model: inherit` so the agent respects the user's model choice
- Include exactly 2-3 examples that are realistic for the project domain
- Reference other agents by role name, not file path
- Description must include both WHAT and WHEN (for Claude's auto-discovery)
- Domain expert agents: emphasize accuracy, terminology, domain knowledge
- Process agents (PM, QA, PO): emphasize checklists, standards, workflows
- Development agents: emphasize patterns, conventions, testing
