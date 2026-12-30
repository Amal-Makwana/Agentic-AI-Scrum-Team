---
name: build-story
description: Take one approved story through development, review and test.
argument-hint: "[STORY-nnn]"
disable-model-invocation: true
---

Build $ARGUMENTS.

Check first that it is `ready`, is in the current sprint, and the design is approved. Otherwise stop and say why.

1. Set state `in-progress`. Create the handoff file from the template.
2. Run `backend-developer`, then `frontend-developer`, one after the other. Skip a layer the story does not touch.
3. Set `in-review`. Run `code-reviewer`. Record its findings in the handoff file.
4. Send "must fix" items back to the right developer, then review again.
5. Set `in-test`. Run `qa-engineer`.
6. Send defects back to the developer, then repeat review and test.
7. When the Definition of Done is met, set `done` and commit on the sprint branch.

In each delegation name the story, the files to read and the file to write. Allow two rework rounds in total, then set `blocked` and ask me.
