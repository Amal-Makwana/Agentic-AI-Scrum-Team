---
name: spike
description: Investigate a technical question before committing to it.
argument-hint: "[question]"
disable-model-invocation: true
---

Investigate: $ARGUMENTS

Ask `architect` to compare two or three options using current documentation, and to write an ADR with a recommendation, trade-offs, cost and usage limits, and source links. Any trial code goes in `spikes/` and is not reused in the product. Ask me to choose.
