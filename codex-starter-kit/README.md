# Agentic AI Scrum Team — Codex Starter Kit

A reusable, technology-agnostic framework for an AI-enabled Scrum team, with ChatGPT and GitHub as the initial implementation environment.

**Status:** Phase 1 — framework architecture. The directories below establish the structure; detailed personas, processes, prompts and automation will be developed and approved in subsequent phases.

## Agreed operating model

| Dimension | Decision |
|---|---|
| Autonomy | Agents execute most lifecycle activities; a human approves all key decisions |
| Scope | Complete software lifecycle, from discovery through production operations and continuous improvement |
| Methodology | Scrum |
| Team | Product Owner, Scrum Master, Architect, Developer and QA Engineer |
| Governance | One human approver |
| Collaboration | Hybrid: central coordination with direct agent collaboration where appropriate |
| Architecture | Technology-agnostic core, platform-specific adapters |
| Source of truth | GitHub; an optional management application may be added later |
| Initial platform | ChatGPT + GitHub |
| Implementation | Manual validation first, automation later |

## Structure

| Directory | Purpose |
|---|---|
| [governance](governance/) | Operating model, authority boundaries, approvals and decision records |
| [personas](personas/) | Five core role definitions |
| [processes](processes/) | Scrum and end-to-end delivery workflows |
| [prompts](prompts/) | Reusable instructions for defined activities |
| [skills](skills/) | Reusable capability definitions |
| [templates](templates/) | Standard deliverables and handover formats |
| [orchestration](orchestration/) | Coordination, dependencies and escalation |
| [evaluations](evaluations/) | Validation of agent and workflow quality |
| [platform-adapters](platform-adapters/) | Platform-specific integration without changing the core |
| [examples](examples/) | Pilot scenarios and reference implementations |

## Roadmap

1. Framework architecture
2. Governance and operating principles
3. Agent personas
4. Process library
5. Prompt and skills library
6. Orchestration and handovers
7. Pilot project
8. Automation

## Open decision

Project distribution and configuration: standalone framework copies, a shared central framework, or a central framework with project-specific overrides. This remains to be confirmed.

See [AGENTS.md](AGENTS.md) for repository-level working instructions and [governance/operating-model.md](governance/operating-model.md) for the current design baseline.
