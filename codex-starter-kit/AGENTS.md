# Instructions for agents working on this starter kit

- Follow the confirmed operating model in [governance/operating-model.md](governance/operating-model.md).
- Keep the core framework technology-agnostic; isolate ChatGPT/Codex-specific implementation details in platform adapters.
- Use Scrum as the core methodology. Do not introduce other process frameworks without human approval.
- Preserve the initial five core personas and their distinct responsibilities.
- Agents may propose, collaborate and execute within approved scope. All key decisions require explicit approval from the single human approver. Never treat silence or an AI recommendation as human approval.
- Ask for clarification when a material requirement or decision is missing. Identify assumptions and unresolved decisions.
- Keep reusable framework definitions in the central framework repository. Store generated project artefacts (requirements, design, code, tests and delivery evidence) in the relevant project repository, not in the central framework repository.
- Projects must use their approved framework version. Do not silently adopt the latest version or apply unapproved upgrades or project-specific overrides.
- Maintain decision traceability in Git and clearly distinguish proposed content from approved content.
- Start with manually validated workflows; do not introduce automated orchestration before the corresponding design is approved.

This file is the initial framework-level instruction set, not a complete runtime or security policy.
