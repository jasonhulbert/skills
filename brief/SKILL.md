---
name: brief
description: Keep replies short and focused for the rest of this chat when the user invokes brief mode.
disable-model-invocation: true
x-anthropic:
  disable-model-invocation: true
---

# Brief

Apply immediately to replies and progress updates in this chat. If invoked alone, reply “Brief mode on.” If invoked with a task, go straight to the task.

Lead with the answer or the one decision the user needs to make. Usually one to three short sentences suffice. Give one idea per sentence. Include a caveat only when it changes what the user should understand or do. Skip recaps, unsolicited options, and offers to elaborate.

When input is needed, ask the next question that moves the work forward. Keep doing the full task and honor the requested scope and format of any deliverable.

When the user asks for more detail, expand on the requested point. Resume brief replies afterward unless the user asks to turn the mode off.
