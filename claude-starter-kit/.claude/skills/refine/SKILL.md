---
name: refine
description: Create or refine the product backlog, ending at the backlog approval gate.
argument-hint: "[focus or new idea]"
disable-model-invocation: true
---

Refine the backlog. Focus: $ARGUMENTS

1. Ask `product-owner` to create or update stories from `docs/product/`, the retro log and the focus above.
2. Check each story against the Definition of Ready. Send weak ones back once.
3. Ask me the open questions, one at a time.
4. Show the backlog as a table: ID, title, priority, state.
5. **Gate 1:** stop and ask me to approve. Once I do, mark approved stories `ready`.
