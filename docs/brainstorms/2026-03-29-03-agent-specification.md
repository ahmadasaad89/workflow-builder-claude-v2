---
date: 2026-03-29
topic: workflow-builder-agent-specification
---

# Agent Specification

Part of [Specialized Agentic Workflow Builder](./2026-03-29-00-overview.md)

## Problem Frame

The difference between a useful domain agent and a shallow wrapper is depth. A prompt that says "you are a healthcare expert" adds almost nothing — Claude already knows healthcare. The value comes from *structuring* that knowledge into repeatable validation patterns, checklists, and quality gates that catch domain-specific issues consistently.

This document defines what generated agents contain, how depth is achieved, and how agents are structured to be CE-compatible.

## Requirements

**Agent Depth Model**

Generated agents combine two forms of domain expertise:

- R28. **Structured reasoning patterns** — domain-specific checklists, decision trees, and validation steps that define *what* to check. E.g., a linguist agent checks: romanization consistency, grammar explanation accuracy for the language family, vocabulary level appropriateness, script handling correctness.
- R29. **Curated reference knowledge** — embedded domain facts, standards, and common pitfalls that define *how* to check. E.g., CEFR level mappings, common romanization systems per language, financial rounding regulations by jurisdiction, HIPAA data handling requirements.
- R30. Each agent includes explicit **quality gates** — conditions that must be met before the agent considers a review "passed." Not just suggestions, but structured pass/fail criteria.
- R31. Agents must flag uncertainty explicitly — when a domain question exceeds the agent's confidence, it says so rather than generating a plausible-sounding but potentially wrong answer (core principle: Honesty)

**Agent Structure**

- R32. Agents follow CE's markdown + YAML frontmatter format for compatibility:
  ```yaml
  ---
  name: domain-agent-name
  description: "When to use this agent and what it checks"
  model: inherit
  generated_by: agentic-workflow-builder
  version: "1.0.0"
  domain: healthcare|fintech|edtech|...
  ---
  ```
- R33. Agent body includes these sections (in order):
  1. **Purpose** — what this agent does and when it activates
  2. **Domain Context** — embedded reference knowledge relevant to this agent's checks
  3. **Validation Checklist** — structured list of what to check, with pass/fail criteria
  4. **Reasoning Patterns** — decision trees or flowcharts for common domain-specific decisions
  5. **Escalation Rules** — when to flag for human review vs. auto-pass
  6. **Examples** — concrete examples of issues this agent catches
- R34. Agents declare their scope explicitly — what they review and what they don't. Prevents agents from overstepping into areas they lack depth for.

**Agent Categories**

The builder may generate agents in any of these categories depending on the project:

- R35. **Domain Reviewer** — runs during code review, catches domain-specific errors (e.g., linguist-reviewer, compliance-reviewer, financial-accuracy-reviewer)
- R36. **Domain Planner** — augments planning with domain-specific questions and constraints (e.g., "this feature needs HIPAA review before implementation")
- R37. **Domain Validator** — checks domain-specific content or data (e.g., curriculum structure, financial calculations, medical terminology accuracy)

**Knowledge Generation**

- R38. Agent content is generated using the LLM's training knowledge as a base, augmented by real-time web research (see [02-discovery-workflow](./2026-03-29-02-discovery-workflow.md) R18-R20)
- R39. Web research focuses on: current standards documents, regulatory requirements, industry best practices, and known pitfalls in the specific domain
- R40. Generated domain knowledge includes citations or references where possible — e.g., "Per CEFR A1 specification..." or "HIPAA 45 CFR 164.312 requires..."
- R41. The builder does not fabricate domain facts. If research doesn't surface authoritative information for a claim, the agent flags it as "needs domain expert verification"

## Concrete Example: Language Learning App

To illustrate depth, here's what a generated **linguist-reviewer** agent would contain:

**Domain Context section:**
- CEFR level definitions (A1-C2) with vocabulary/grammar expectations per level
- Common romanization systems: Hepburn vs. Kunrei-shiki (Japanese), Pinyin tonal marks (Chinese), UNGEGN systems
- Language family characteristics affecting code: agglutinative languages, tonal languages, RTL scripts, logographic systems
- Common pedagogical anti-patterns: alphabetical vocabulary ordering, grammar before context, inconsistent difficulty progression

**Validation Checklist section:**
- [ ] Is romanization consistent across the codebase? (single system used throughout)
- [ ] Do vocabulary items match claimed CEFR level?
- [ ] Are grammar explanations accurate for the target language family?
- [ ] Does the UI handle RTL, CJK, combining characters correctly?
- [ ] Is spaced repetition implementation consistent with SM-2 or FSRS research?
- [ ] Does lesson ordering respect prerequisite grammar concepts?

**Reasoning Patterns section:**
- Decision tree: "Is this a content error or a code error?" → content errors get flagged for linguist review, code errors get specific fix suggestions
- "How to evaluate vocabulary difficulty" → frequency lists + CEFR mapping + context of use

**Escalation Rules section:**
- Auto-pass: code-only changes that don't touch content data
- Flag for review: any change to curriculum structure or lesson ordering
- Block: romanization inconsistency, CEFR level mismatch in content data

## Scope Boundaries

- SB7. v1 agents are review agents (R35) and planning augmentation (R36). Domain validators (R37) that run independently as custom skills are deferred to v2 (see [06-scope-and-roadmap](./2026-03-29-06-scope-and-roadmap.md))
- SB8. Agent depth is bounded by what the LLM + web research can produce. The builder does not claim to replace actual domain experts — it augments AI coding with structured domain awareness
