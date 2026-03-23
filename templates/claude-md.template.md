# CLAUDE.md Template

Use this template when generating a CLAUDE.md file that wires agents into a project workflow.

## Template

```markdown
# {{PROJECT_NAME}}

{{PROJECT_DESCRIPTION}}

## Project Context

- **Domain:** {{DOMAIN}}
- **Stack:** {{STACK}}
- **Target Users:** {{TARGET_USERS}}

## Agent Roster

{{AGENT_ROSTER_TABLE}}

## Workflow

This project follows a plan-work-review-compound loop with specialized agents at each step.

### Plan Phase
{{PLAN_PHASE_AGENTS}} collaborate to create implementation plans:
- {{PLAN_AGENT_1}} provides {{PLAN_CONTRIBUTION_1}}
- {{PLAN_AGENT_2}} provides {{PLAN_CONTRIBUTION_2}}

### Work Phase
{{WORK_PHASE_AGENTS}} handle implementation:
- {{WORK_AGENT_1}} handles {{WORK_CONTRIBUTION_1}}
- {{WORK_AGENT_2}} handles {{WORK_CONTRIBUTION_2}}

### Review Phase
{{REVIEW_PHASE_AGENTS}} review the output:
- {{REVIEW_AGENT_1}} checks {{REVIEW_CONTRIBUTION_1}}
- {{REVIEW_AGENT_2}} checks {{REVIEW_CONTRIBUTION_2}}

### Compound Phase
{{COMPOUND_PHASE_AGENTS}} capture learnings and improve the flow:
- {{COMPOUND_AGENT_1}} evaluates {{COMPOUND_CONTRIBUTION_1}}
- Capture project domain patterns in CLAUDE.md Patterns section and docs/solutions/
- Evaluate agent performance and propose instruction improvements (requires approval)
- Run `/project-compound` after each plan-work-review cycle

## Commands

- `/project-plan [feature]` — Plan a new feature with domain + process input
- `/project-work [plan]` — Execute a plan with the development team
- `/project-review [PR]` — Review with specialized reviewers
- `/project-compound` — Capture lessons learned and update instructions

## Conventions

{{PROJECT_CONVENTIONS}}

{{ACCEPTED_PATTERNS_SECTION}}

{{KNOWN_DEBT_SECTION}}

## Patterns

{{PROJECT_PATTERNS}}
```

## Placeholder Guide

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{{PROJECT_NAME}}` | Project display name | `Czech Language Learning App` |
| `{{PROJECT_DESCRIPTION}}` | Brief project description | `An interactive app for learning Czech...` |
| `{{DOMAIN}}` | Project domain | `Language education, Czech linguistics` |
| `{{STACK}}` | Technical stack | `React Native, Node.js, PostgreSQL` |
| `{{TARGET_USERS}}` | Who uses this | `English speakers learning Czech` |
| `{{AGENT_ROSTER_TABLE}}` | Markdown table of all agents | Table with Name, Role, Category columns |
| `{{*_PHASE_AGENTS}}` | Agents involved in each phase | `The Project Manager and Czech Language Expert` |
| `{{PROJECT_CONVENTIONS}}` | Project-specific coding conventions | Naming rules, file organization, etc. |
| `{{ACCEPTED_PATTERNS_SECTION}}` | Patterns user marked intentional during audit | `### Accepted Patterns` section with entries. **Existing projects only — omit for greenfield.** |
| `{{KNOWN_DEBT_SECTION}}` | Deferred findings from codebase audit | `## Known Debt` section with entries. **Existing projects only — omit for greenfield.** |
| `{{PROJECT_PATTERNS}}` | Documented patterns to follow | Error handling, testing, etc. |

## Rules

- Every agent in the roster must appear in at least one workflow phase
- Reference agents by role name: "the Czech Language Expert" not "czech-language-expert.md"
- The compound phase must include capturing lessons and updating instructions
- Conventions section should reflect the project's stack and domain
- If appending to an existing CLAUDE.md, add a clear section header: `## Flow Builder: {{PROJECT_NAME}}`
