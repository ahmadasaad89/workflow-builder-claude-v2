# Improvement Report Template

Use this template when generating improvement tracking reports from the compound loop.

## Template

```markdown
# Improvement Report: {{CYCLE_REFERENCE}}

**Date:** {{DATE}}
**Flow:** {{FLOW_NAME}}
**Evaluator:** Flow Builder Self-Improvement Pipeline

## Evaluation Summary

### Cycle Context
- **Work cycle:** {{CYCLE_DESCRIPTION}}
- **Agents involved:** {{AGENTS_INVOLVED}}

### Agent Performance

| Agent | Output Quality | Followed Format | User Corrections | Verdict |
|-------|---------------|-----------------|------------------|---------|
{{AGENT_PERFORMANCE_ROWS}}

### Findings

#### P1 - Update Now
{{P1_FINDINGS}}

#### P2 - Worth Tracking
{{P2_FINDINGS}}

#### P3 - Notes
{{P3_FINDINGS}}

## Changes Applied

### Agent Instruction Updates

| Agent | Section | Change Type | Before | After |
|-------|---------|-------------|--------|-------|
{{AGENT_CHANGES}}

### CLAUDE.md Updates

| Section | Change Type | Detail |
|---------|-------------|--------|
{{CLAUDE_MD_CHANGES}}

## Lessons Documented

| Lesson | Category | File |
|--------|----------|------|
{{LESSONS_DOCUMENTED}}

## Metrics

- **Agents evaluated:** {{AGENTS_EVALUATED}}
- **Improvements proposed:** {{IMPROVEMENTS_PROPOSED}}
- **Improvements applied:** {{IMPROVEMENTS_APPLIED}}
- **Lessons documented:** {{LESSONS_DOCUMENTED_COUNT}}

## Approval

- **Status:** {{APPROVAL_STATUS}}
- **Approved by:** {{APPROVER}}
- **Date:** {{APPROVAL_DATE}}
```

## Placeholder Guide

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{{CYCLE_REFERENCE}}` | Identifier for the work cycle | `feat/user-onboarding` |
| `{{DATE}}` | Date of evaluation | `2026-03-20` |
| `{{FLOW_NAME}}` | Name of the project flow | `Czech Language Learning App` |
| `{{CYCLE_DESCRIPTION}}` | Brief description of the work cycle | `Implemented user onboarding flow` |
| `{{AGENTS_INVOLVED}}` | Agents that participated | `Czech Language Expert, Developer, QA Engineer` |
| `{{AGENT_PERFORMANCE_ROWS}}` | Table rows for each agent | One row per agent with quality metrics |
| `{{P1_FINDINGS}}` | Critical findings (3+ occurrences) | Numbered list of P1 issues |
| `{{P2_FINDINGS}}` | Important findings (2 occurrences) | Numbered list of P2 issues |
| `{{P3_FINDINGS}}` | Minor notes (single occurrence) | Bullet list of observations |
| `{{AGENT_CHANGES}}` | Table rows for agent file changes | Before/after snapshots |
| `{{CLAUDE_MD_CHANGES}}` | Table rows for CLAUDE.md changes | Section and detail |
| `{{LESSONS_DOCUMENTED}}` | Table rows for documented lessons | Lesson name, category, file path |
| `{{AGENTS_EVALUATED}}` | Count of agents evaluated | `5` |
| `{{IMPROVEMENTS_PROPOSED}}` | Count of proposals | `3` |
| `{{IMPROVEMENTS_APPLIED}}` | Count of applied changes | `2` |
| `{{LESSONS_DOCUMENTED_COUNT}}` | Count of lessons written | `1` |
| `{{APPROVAL_STATUS}}` | Whether changes were approved | `Approved`, `Partial`, `Rejected` |
| `{{APPROVER}}` | Who approved | `Ahmed Hasaad` |
| `{{APPROVAL_DATE}}` | When approved | `2026-03-20` |

## File Placement

Save improvement reports to `docs/evaluations/improvement-[date]-[slug].md` in the target project.
