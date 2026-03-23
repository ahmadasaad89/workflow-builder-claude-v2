# Audit Report Template

Use this template when generating codebase audit reports during existing project onboarding.

## Template

```markdown
# Codebase Audit: {{PROJECT_NAME}}

**Date:** {{DATE}}
**Stack:** {{DETECTED_STACK}}
**Project origin:** {{PROJECT_ORIGIN}}
**Files scanned:** {{FILES_SCANNED}} (of {{TOTAL_SOURCE_FILES}} source files)
**Findings:** {{TOTAL_FINDINGS}} ({{CRITICAL_COUNT}} critical, {{WARNING_COUNT}} warning, {{INFO_COUNT}} info)

## Summary

| Category | Critical | Warning | Info |
|----------|----------|---------|------|
{{SUMMARY_TABLE_ROWS}}

## Findings

{{FINDINGS_LIST}}

## Detected Patterns

{{DETECTED_PATTERNS}}

## Detected Conventions

{{DETECTED_CONVENTIONS}}
```

## Placeholder Guide

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{{PROJECT_NAME}}` | Name of the project being audited | `Task Manager App` |
| `{{DATE}}` | Date of the audit | `2026-03-23` |
| `{{DETECTED_STACK}}` | Stack and framework detected | `Next.js 14 + TypeScript + Tailwind + Prisma` |
| `{{PROJECT_ORIGIN}}` | From pre-brainstorm Q1 | `Vibe-coded` |
| `{{FILES_SCANNED}}` | Number of files actually scanned | `47` |
| `{{TOTAL_SOURCE_FILES}}` | Total source files in project | `47` |
| `{{TOTAL_FINDINGS}}` | Total number of findings | `12` |
| `{{CRITICAL_COUNT}}` | Number of critical findings | `3` |
| `{{WARNING_COUNT}}` | Number of warning findings | `5` |
| `{{INFO_COUNT}}` | Number of info findings | `4` |
| `{{SUMMARY_TABLE_ROWS}}` | Category breakdown rows | One row per category with counts |
| `{{FINDINGS_LIST}}` | All findings using the finding schema | See `audit-report-format.md` for schema |
| `{{DETECTED_PATTERNS}}` | Patterns that may be intentional | Bulleted list for user validation |
| `{{DETECTED_CONVENTIONS}}` | Conventions extracted from code | Naming, organization, styling, etc. |

## Rules

- Every finding must use the schema from `skills/fb-init/references/audit-report-format.md`
- Finding IDs are sequential: F1, F2, F3, etc.
- All findings start with `Status: open` — status changes during post-audit brainstorm and triage
- Detected Patterns are NOT pre-classified as issues — they are listed for user validation
- Detected Conventions reflect what the code actually does, not what it should do
- For projects with > 500 source files, note which files were sampled
- For monorepos, note which packages were audited

## File Placement

Save audit reports to `docs/audits/{date}-initial-audit.md` in the target project.
