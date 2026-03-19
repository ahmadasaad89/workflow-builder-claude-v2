# Skill File Template

Use this template when generating skill files (SKILL.md) for a project flow.

## Template for User-Invocable Skills (Commands)

```markdown
---
name: {{SKILL_NAME}}
description: {{SKILL_DESCRIPTION}}
argument-hint: "{{ARGUMENT_HINT}}"
disable-model-invocation: true
---

# {{SKILL_TITLE}}

{{SKILL_INTRODUCTION}}

## Input

<input> #$ARGUMENTS </input>

## Workflow

### Step 1: {{STEP_1_TITLE}}

{{STEP_1_INSTRUCTIONS}}

### Step 2: {{STEP_2_TITLE}}

{{STEP_2_INSTRUCTIONS}}

### Step 3: {{STEP_3_TITLE}}

{{STEP_3_INSTRUCTIONS}}

## Success Criteria

- [ ] {{CRITERION_1}}
- [ ] {{CRITERION_2}}
- [ ] {{CRITERION_3}}
```

## Template for Background Knowledge Skills

```markdown
---
name: {{SKILL_NAME}}
description: {{SKILL_DESCRIPTION}}
user-invocable: false
---

# {{SKILL_TITLE}}

{{KNOWLEDGE_CONTENT}}
```

## Placeholder Guide

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{{SKILL_NAME}}` | Kebab-case skill name | `project-plan` |
| `{{SKILL_DESCRIPTION}}` | What + when description | `Create implementation plans for the Czech app. Use when starting a new feature or user story.` |
| `{{ARGUMENT_HINT}}` | What arguments the skill expects | `[feature description]` |
| `{{SKILL_TITLE}}` | Human-readable title | `Project Planning` |
| `{{SKILL_INTRODUCTION}}` | Brief description of what this skill does | `Plan features for the Czech language learning app...` |
| `{{STEP_N_TITLE}}` | Step heading | `Research Existing Patterns` |
| `{{STEP_N_INSTRUCTIONS}}` | Detailed step instructions | `Search the codebase for similar features...` |
| `{{CRITERION_N}}` | Completion criteria | `Plan includes acceptance criteria for each requirement` |

## Rules

- Use `disable-model-invocation: true` for skills with side effects (creating files, git operations)
- Use `user-invocable: false` for background knowledge that Claude should auto-load
- Keep SKILL.md under 500 lines; split detailed content into `references/` files
- Link reference files with proper markdown: `[filename.md](./references/filename.md)`
- Use `$ARGUMENTS` for user input; individual args via `$0`, `$1`, `$2`
