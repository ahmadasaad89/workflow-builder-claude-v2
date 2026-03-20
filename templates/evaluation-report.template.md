# Evaluation Report Template

Use this template when generating combined evaluation reports for agents.

## Template

```markdown
# Evaluation Report: {{AGENT_NAME}}

**Date:** {{DATE}}
**Flow:** {{PROJECT_NAME}}
**Reviewer:** Flow Builder Evaluation Pipeline

## Static Review

{{AGENT_REVIEW_OUTPUT}}

## Dry-Run Test

{{DRY_RUN_OUTPUT}}

## Overall Verdict: {{VERDICT}}

### Issues to Resolve

{{ISSUES_LIST}}

### Approval Status

- **Status:** {{APPROVAL_STATUS}}
- **Approved by:** {{APPROVER}}
- **Date:** {{APPROVAL_DATE}}
```

## Placeholder Guide

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{{AGENT_NAME}}` | Name of the agent being evaluated | `czech-language-expert` |
| `{{DATE}}` | Date of evaluation | `2026-03-20` |
| `{{PROJECT_NAME}}` | Name of the project flow | `Czech Language Learning App` |
| `{{AGENT_REVIEW_OUTPUT}}` | Full output from the agent-reviewer | Static analysis findings |
| `{{DRY_RUN_OUTPUT}}` | Full output from the dry-run simulator | Simulation results |
| `{{VERDICT}}` | Overall assessment | `PASS`, `NEEDS WORK`, or `FAIL` |
| `{{ISSUES_LIST}}` | Combined P1/P2 issues from both reviews | Checklist of issues |
| `{{APPROVAL_STATUS}}` | Whether the agent was approved | `Approved`, `Pending`, `Rejected` |
| `{{APPROVER}}` | Who approved (user or "pending") | `Ahmed Hasaad` |
| `{{APPROVAL_DATE}}` | When approved | `2026-03-20` |

## Verdict Rules

- **PASS**: No P1 issues, 2 or fewer P2 issues, all dry-run criteria pass
- **NEEDS WORK**: No P1 issues but 3+ P2 issues, or 1-2 dry-run criteria fail
- **FAIL**: Any P1 issue, or 3+ dry-run criteria fail

## File Placement

Save evaluation reports to `docs/evaluations/[agent-name]-eval.md` in the target project.
