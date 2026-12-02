# Skills

Personal agent skills for Claude Code and Codex. Each active skill has its own top-level directory. Retired skills are preserved in [_archive](_archive/). Install a skill by linking its repository directory directly into `~/.claude/skills` for Claude Code and `~/.agents/skills` for Codex.

The three planning and delivery skills are explicitly invoked. Use `$vision`, `$shape`, or `$coordinate` in Codex and `/vision`, `/shape`, or `/coordinate` in Claude Code.

## Planning and Delivery

Start with what you want to accomplish. The same skills apply to a project starting from an idea, a multi-team effort, or a change to a running system. Use whichever skill helps with the decision at hand. A clear request can go straight to implementation, even in an empty repository.

### Choosing a Flow

See the [usage guide](USAGE.md) for prompts you can copy, including how to go from a brief to a verified first milestone in an empty directory.

| What you need now | Where to start | Where you can stop |
| --- | --- | --- |
| Fix or build something you can already describe | Give the implementer the request directly. | The intended user can use the result and the agent has checked it. |
| Capture a rough opportunity | Use [vision](vision/SKILL.md) to test the premise against the circumstances and sharpen the wording. | A short passage you can park in your notes or backlog. |
| Settle a product choice or brief another implementer | Use [shape](shape/SKILL.md) with the question, a vision, or what you have learned so far. | An answer in chat, or a concise brief if the work changes hands. |
| Organize work across milestones, runs, or owners | Use [coordinate](coordinate/SKILL.md) to choose the next verifiable outcome. Specify whether you want a plan, assignments, or delegated execution. | The requested plan or handoff, or the verified result when execution was requested. |

**Running a large effort.** Keep the overall outcome and the dependencies between teams visible. Give detail to the work people can take on now. Revisit the map after each milestone using what worked, what failed, and what that means for the next investment. For a broad refactor, evidence that old and new clients can coexist may determine when other teams can start migrating.

**Milestone feedback.** The agent handles routine checks as it works. A completed milestone is a good time to show you the result and ask for feedback that could guide later work. While you consider it, the agent continues authorized work your answer wouldn’t change. It pauses only the work that depends on your decision.

### Walkthrough: a field notebook from scratch

| What you give the agent | What you capture |
| --- | --- |
| `$vision` Two crew leads say they use paper where there’s no signal. They need to pass observations to the next shift. Help me put the idea into words. | A vision you can park or build from. “A crew can record what it sees offline and trust that the next shift can recover it at base.” |
| `$coordinate` We have an empty repo, one field device, and a crew lead willing to try it. What should we build first? | A short map. First, record one observation offline and recover it after restarting the device. Later, let the next shift retrieve it at base. |
| Build the first milestone. Try the restart with the crew lead and tell me what happens. | The agent opens with “I’ll verify offline recovery by saving an entry, restarting the device offline, and comparing the recovered text.” It proceeds and reports the finding: the entry survives, but the lead reads “Saved” as “the next shift can see it.” |
| `$shape` Given that finding, what should “Saved” promise? | An agreed distinction to keep in the map. “On this device” means the entry survives a restart. “Available at base” means the next shift can retrieve it. |

Give that decision back to the implementer in the same chat: “Build the handoff for one observation. Show ‘On this device’ while offline. Show ‘Available at base’ only when the next shift can retrieve it.” The trial changed what counts as a working handoff. If the entry had disappeared on restart, reliable local storage would still be the next milestone.

### A decision during a direct fix

“Fix duplicate invoices on retry” can start with a reproduction. Suppose the agent discovers that an intentional second invoice can have the same customer and amount. It checks the contract for a way to distinguish a retry. If existing clients supply no identifier, silently choosing a rule could discard legitimate invoices. The agent explains the choice and its consequences, then waits on that part of the fix. Once the owner answers, it resumes from the reproduction and verifies both cases.

Either person can raise the decision in the same chat. A skill invocation is optional. For a new installation, include these rules in the standing Codex and Claude instructions so they also apply to direct requests.

> Before implementing, briefly tell the owner the intended outcome and how you will verify it. For a large effort, give the overall aim and the check for the next authorized milestone. A sentence in chat is enough. If a ticket or milestone already states both, point to it. Proceed with authorized work immediately without waiting for approval of the statement. Adapt the check as you learn and report what you observed against the stated outcome.
>
> During implementation, check existing decisions, contracts, and evidence before asking about an ambiguity. Use judgment for routine choices. If you or the owner identifies an unresolved choice that changes the intended behavior, scope, compatibility, or an irreversible outcome, pause the affected work. Explain the finding and the practical consequences of the options. Recommend one when the evidence supports it. Preserve valid changes and verification evidence. Continue independent work within scope. Once the owner answers, resume the original task in the same conversation and verify the result unless the owner asks to stop.

### Carrying intent between runs

Keep the owner's outcome and examples where they were agreed. Link to the original passage when the next worker can read it. Otherwise carry the essential wording into the handoff. Add a brief when someone needs one, and tickets when separate owners or runs need assignments. Within a ticket set, the manifest carries shared intent and names who checks the combined result.

## Other Skills

| Skill | Purpose |
| --- | --- |
| `blueprint-diagram` | Build interactive isometric diagrams in a blueprint style for systems, workflows, and event flows. |
| `brief` | Keep replies short for the rest of the chat. Ask for detail on any point or say “brief mode off.” |
| `handoff` | Compress the current conversation into a document another agent can pick up. |
| `investigate-bug` | Find a bug's root cause and propose a fix. Waits for approval before changing code. |
| `obsidian-cli` | Use the Obsidian CLI when the Obsidian MCP server is unavailable or lacks an operation. |
| `rundown` | Summarize in plain language what was merged or deployed across one or more repositories in a timeframe. |
| `ste` | Write a response with Standard Technical English structure and grammar controls. |
| `take-stock` | Summarize the current state of work without changing it. |
| `technical-research` | Compare current technical options against your requirements and recommend one with evidence. |
| `wat` | Clarify a response, idea, or subject. |
