---
date: 2026-03-29
topic: workflow-builder-discovery-workflow
---

# Discovery Workflow

Part of [Specialized Agentic Workflow Builder](./2026-03-29-00-overview.md)

## Problem Frame

The builder needs to understand the user's project domain deeply enough to generate genuinely useful agents. It must balance thoroughness (ask enough to generate good agents) with efficiency (don't waste the user's time with questions it can answer by scanning).

Two entry points exist: brownfield (existing repo) and greenfield (new project). Both converge on the same proposal and generation steps.

## Requirements

**Brownfield Path (Existing Repo)**

- R11. The builder scans the repository to infer: project structure, tech stack, domain signals (file names, dependencies, content, terminology), and architecture patterns
- R12. Scanning identifies the project's domain(s) with confidence levels — e.g., "This appears to be a healthcare application (high confidence) with a billing component (medium confidence)"
- R13. After scanning, the builder asks targeted questions only about what couldn't be inferred — estimated 2-5 questions, not a full interview
- R14. Scanning does not diagnose code quality issues or propose fixes — it reads for domain understanding only (diagnosis deferred, see [06-scope-and-roadmap](./2026-03-29-06-scope-and-roadmap.md))

**Greenfield Path (New Project)**

- R15. The builder conducts a conversational discovery session: what the project does, who it's for, the domain and its challenges, quality/accuracy requirements
- R16. Discovery uses structured questions (multiple choice when natural options exist) to keep the conversation efficient
- R17. Discovery session targets 5-10 questions to gather enough context for a useful agent proposal

**Domain Research**

- R18. After discovery (either path), the builder uses the LLM's training knowledge augmented with real-time web research to build domain understanding
- R19. Web research covers: current domain standards, regulatory requirements, best practices, common pitfalls, and quality benchmarks relevant to the identified domain
- R20. Research results are used to generate agent content — they are not presented to the user as a separate step (see [03-agent-specification](./2026-03-29-03-agent-specification.md) for how research becomes agent depth)

**Agent Proposal**

- R21. The builder presents a complete list of proposed agents with: name, purpose, what it checks/validates, and why it's needed for this specific project
- R22. The proposal explains how agents relate to each other and to existing CE agents (if CE is installed)
- R23. The user can accept all, remove individual agents, request modifications, or ask for additional agents
- R24. One round of feedback, then generation proceeds — the proposal step is not an extended negotiation

**Generation**

- R25. Accepted agents are generated as project-local files (see [04-architecture](./2026-03-29-04-architecture.md) for output format and location)
- R26. Generation includes a summary of what was created and how to use it (which agents fire during review, what rules were added to CLAUDE.md)
- R27. The builder offers to do a quick validation: run the generated agents against a sample of existing code to demonstrate they produce useful feedback

## Flow Summary

```
Brownfield:                          Greenfield:
┌─────────────┐                      ┌─────────────────┐
│ Scan Repo   │                      │ Ask 5-10        │
│ for domain  │                      │ discovery       │
│ signals     │                      │ questions       │
└──────┬──────┘                      └────────┬────────┘
       │                                      │
       ▼                                      │
┌─────────────┐                               │
│ Ask 2-5     │                               │
│ gap-filling │                               │
│ questions   │                               │
└──────┬──────┘                               │
       │                                      │
       └──────────────┬───────────────────────┘
                      │
                      ▼
              ┌───────────────┐
              │ Web research  │
              │ for domain    │
              │ depth         │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │ Present agent │
              │ proposal      │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │ User review   │
              │ & approval    │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │ Generate      │
              │ agents        │
              └───────┬───────┘
                      │
                      ▼
              ┌───────────────┐
              │ Optional      │
              │ validation    │
              └───────────────┘
```

## Scope Boundaries

- SB5. The builder does not persist discovery results beyond the current session — if the user re-runs discovery, it starts fresh (update mechanism is separate, see [04-architecture](./2026-03-29-04-architecture.md))
- SB6. The builder does not create project scaffolding, boilerplate, or any code — it only generates agent configuration files
