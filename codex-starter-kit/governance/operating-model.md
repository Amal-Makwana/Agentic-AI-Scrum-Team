# Operating model

Status: confirmed design direction; detailed governance policy pending.

## Principles

- Autonomous execution with human approval of all key decisions.
- One human approver.
- End-to-end software delivery lifecycle.
- Scrum as the core methodology.
- Five role-based personas supported by reusable capability-based skills and prompts.
- Hybrid collaboration: central workflow coordination and direct role-to-role collaboration when appropriate.
- Traceable decisions, human approvals and handovers.
- Technology-agnostic core with platform-specific implementation layers.
- GitHub as the primary source of truth; an optional management application may be introduced later.
- Central repository for reusable framework definitions; separate project repositories for generated project artefacts, including requirements, design, code, tests and delivery evidence.
- Projects use a specific, approved framework version, with controlled upgrades and project-specific overrides.
- Manual validation in ChatGPT + GitHub before automated orchestration.

## To define and approve in Phase 2

- Authority boundaries and approval gates, including which decisions are key.
- Decision record and approval evidence format.
- Escalation and exception handling.
- Quality, security and operational safeguards.
- Version reference format, controlled upgrade procedure, and project-level configuration and override authority.

Agents must not infer human approval. Until detailed policies are agreed, seek explicit human approval before proceeding with a key decision.
