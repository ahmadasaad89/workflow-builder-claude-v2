---
date: 2026-03-29
topic: workflow-builder-product-definition
---

# Product Definition

Part of [Specialized Agentic Workflow Builder](./2026-03-29-00-overview.md)

## Problem Frame

Developers using AI coding tools get generic assistance regardless of their project's domain. A healthcare app, a fintech platform, and a language learning tool all receive the same AI behavior — syntactically correct code that lacks domain awareness.

This leads to:
- Domain errors that compile but are wrong (incorrect financial calculations, linguistically inaccurate content, compliance violations)
- Wasted review cycles catching domain issues that a domain-aware agent would prevent
- Developers needing deep domain expertise *and* coding skills, when the AI should bridge that gap

The Compound Engineering Plugin solves the *workflow* problem (structured planning, reviewing, working). This product solves the *domain* problem by generating agents that understand your specific project's domain.

## Requirements

**Value Proposition**

- R1. The product generates domain-expert agents that are measurably better than a generic agent for the user's specific project
- R2. Generated agents encode structured domain reasoning, not just "you are a domain expert" system prompts
- R3. The product handles any domain — it is not limited to pre-built domain packs

**Target Users**

- R4. Primary users are developers building domain-specific software who use Claude Code as their AI coding tool
- R5. The product serves both solo developers starting new projects (greenfield) and developers onboarding AI to existing codebases (brownfield)
- R6. Users may or may not have the Compound Engineering Plugin installed — the product works either way, but is enhanced by CE

**User Experience**

- R7. The onboarding flow takes under 10 minutes from install to having working domain agents in the project
- R8. For brownfield projects, the builder scans the repo first and asks targeted questions only about what it couldn't infer (see [02-discovery-workflow](./2026-03-29-02-discovery-workflow.md))
- R9. For greenfield projects, the builder conducts a conversational discovery session
- R10. The user reviews and approves the proposed agents before generation — no black-box agent creation

## Success Criteria

- SC1. A user with a domain-specific project can go from zero to working domain agents in a single session
- SC2. Generated agents catch domain-specific issues that CE's generic reviewers miss (testable by running both against the same codebase)
- SC3. The builder successfully generates useful agents for at least 5 distinct domains during initial testing (e.g., healthcare, fintech, edtech, e-commerce, gaming)
- SC4. Users who have generated agents report that the agents surface useful domain feedback, not just noise
- SC5. Generated agents work without CE installed (as project-local CLAUDE.md rules and agent files)

## Scope Boundaries

- SB1. This product generates agents; it does not replace CE's development workflows (brainstorm, plan, work, review)
- SB2. v1 does not include code diagnosis/fixing for brownfield projects — it scans for domain understanding only
- SB3. v1 does not include custom slash commands or domain-specific skills — only CLAUDE.md rules and agent definitions (see [06-scope-and-roadmap](./2026-03-29-06-scope-and-roadmap.md))
- SB4. Monetization strategy is deferred — v1 is fully open-source with no premium gates
