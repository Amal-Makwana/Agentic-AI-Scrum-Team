---
name: fix-bug
description: Reproduce, fix and verify a defect.
argument-hint: "[what went wrong]"
disable-model-invocation: true
---

Fix this bug: $ARGUMENTS

1. Ask `qa-engineer` to reproduce it with a failing test. If it cannot, ask me for more detail.
2. Ask the right developer to find the root cause and fix it. The failing test must not be weakened.
3. Run `code-reviewer`, then `qa-engineer`.
4. Tell me the cause, the fix and the evidence, and ask before merging to `main`.
