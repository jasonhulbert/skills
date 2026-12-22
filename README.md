# Skills

Personal agent skills for Claude Code and Codex. Each active skill has its own top-level directory. Archived skills are in [_archive](_archive/). Install a skill by linking its repository directory directly into `~/.claude/skills` for Claude Code and `~/.agents/skills` for Codex.

Invoke the planning skills explicitly. Use `$vision` or `$shape` in Codex and `/vision` or `/shape` in Claude Code.

## Planning and Delivery

Start with what you want to accomplish. The same skills apply to a project starting from an idea, a multi-team effort, or a change to a running system. Use whichever skill helps with the decision at hand. A clear request can go straight to implementation, even in an empty repository.

### Choosing a Flow

| What you need now | Where to start | Where you can stop |
| --- | --- | --- |
| Fix or build something you can already describe | Give the implementer the request directly. | The intended user can use the result and the agent has checked it. |
| Capture a rough opportunity | Use [vision](vision/SKILL.md) to test the premise against the circumstances and sharpen the wording. | A short passage you can park in your notes or backlog. |
| Settle a product choice or brief another implementer | Use [shape](shape/SKILL.md) with the question, a vision, or what you have learned so far. | An answer in chat, or a concise brief if the work changes hands. |

### Walkthrough: a field notebook from scratch

| What you give the agent | What you capture |
| --- | --- |
| `$vision` Two crew leads say they use paper where there’s no signal. They need to pass observations to the next shift. Help me put the idea into words. | A vision you can park or build from. “A crew can record what it sees offline and trust that the next shift can recover it at base.” |
| Build an offline notebook in this empty repo. Try it with the crew lead on our field device. Check that an observation survives a restart. | The agent saves an observation, restarts the device offline, and confirms that the text matches. The crew lead reads “Saved” as “the next shift can see it.” |
| `$shape` Given that finding, what should “Saved” promise? | “On this device” means the entry survives a restart. “Available at base” means the next shift can retrieve it. |

Give that decision back to the implementer in the same chat: “Build the handoff for one observation. Show ‘On this device’ while offline. Show ‘Available at base’ only when the next shift can retrieve it.” The trial changed what counts as a working handoff. If the entry had disappeared on restart, the agent would need to fix local storage first.

### A decision during a direct fix

“Fix duplicate invoices on retry” can start with a reproduction. Suppose the agent discovers that an intentional second invoice can have the same customer and amount. It checks the contract for a way to distinguish a retry. If existing clients supply no identifier, silently choosing a rule could discard legitimate invoices. The agent explains the choice and its consequences, then waits on that part of the fix. Once the owner answers, it resumes from the reproduction and verifies both cases.

Either person can raise the decision in the same chat. A skill invocation is optional. For a new installation, include these rules in the standing Codex and Claude instructions so they also apply to direct requests.

> Before implementing, briefly tell the owner the intended outcome and how you will verify it. For a large effort, give the overall aim and the check for the next authorized milestone. A sentence in chat is enough. If a ticket or milestone already states both, point to it. Proceed with authorized work immediately without waiting for approval of the statement. Adapt the check as you learn and report what you observed against the stated outcome.
>
> During implementation, check existing decisions, contracts, and evidence before asking about an ambiguity. Use judgment for routine choices. If you or the owner identifies an unresolved choice that changes the intended behavior, scope, compatibility, or an irreversible outcome, pause the affected work. Explain the finding and the practical consequences of the options. Recommend one when the evidence supports it. Preserve valid changes and verification evidence. Continue independent work within scope. Once the owner answers, resume the original task in the same conversation and verify the result unless the owner asks to stop.

### Carrying intent between runs

Use [handoff](handoff/SKILL.md) when another agent needs to pick up the work. Include the agreed outcome, examples, and what you verified. Link to the original discussion if the next agent can read it.

## Other Skills

| Skill | Purpose |
| --- | --- |
| `blueprint-diagram` | Build interactive isometric diagrams in a blueprint style for systems, workflows, and event flows. |
| `brief` | Keep replies short for the rest of the chat. Ask for detail on any point or say “brief mode off.” |
| `expert-prompt` | Write a short prompt from a named expert’s perspective, compare approaches, and carry out the best one. |
| `handoff` | Compress the current conversation into a document another agent can pick up. |
| `investigate-bug` | Find a bug's root cause and propose a fix. Waits for approval before changing code. |
| `rundown` | Summarize in plain language what was merged or deployed across one or more repositories in a timeframe. |
| `ste` | Write a response with Standard Technical English structure and grammar controls. |
| `take-stock` | Summarize the current state of work without changing it. |
| `technical-research` | Compare current technical options against your requirements and recommend one with evidence. |
| `wat` | Clarify a response, idea, or subject. |
