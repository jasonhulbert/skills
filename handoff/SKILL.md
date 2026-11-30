---
skill_name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
x-anthropic:
  disable-model-invocation: true
---

Write a handoff prompt summarizing the current conversation so a fresh agent can continue the work.

Save the prompt to the temporary directory of the user's OS - not the current workspace.

Do not duplicate content already captured in other artifacts. For general handoffs, reference them by path or URL instead.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the prompt accordingly.
