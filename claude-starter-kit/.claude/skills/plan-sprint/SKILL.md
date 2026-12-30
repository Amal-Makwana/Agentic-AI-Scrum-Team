---
name: plan-sprint
description: Plan a sprint and design it, ending at the design approval gate.
argument-hint: "[sprint number]"
disable-model-invocation: true
---

Plan sprint $ARGUMENTS.

1. Read the backlog and retro log. Stop if there are no `ready` stories.
2. Propose a sprint goal and at most three stories. The first sprint takes one story plus project set-up.
3. Write `docs/sprints/sprint-n.md`.
4. Ask `architect` for the design and API contract.
5. If any story has a screen, ask `ux-designer` for UX notes, giving it the API contract.
6. **Gate 2:** summarise goal, stories, design choices and risks. Stop until I approve. Write no code before that.
