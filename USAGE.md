# Using vision, shape, and coordinate

Imagine a neighborhood tool library. Volunteers lend out drills and saws, and they need to know what is available. The prompts below follow that idea from a rough observation to a first trial. Start wherever your own work stands. The examples use Codex syntax. In Claude Code, use `/vision`, `/shape`, and `/coordinate`.

## Capture an opportunity with vision

> $vision Our volunteers call each other to find out who has the drill. We already keep a spreadsheet, but it often falls behind. Help me figure out what's going wrong and capture the opportunity in a short note I can park.

Bring an observation and your current thinking. The agent might ask when the spreadsheet falls behind. If loans usually go unrecorded during a busy pickup, the resulting vision could be: “A volunteer can record a loan while handing over the tool, so the next volunteer can tell who has it.” You can stop with that sentence.

## Prepare a brief with shape

> $shape Use that vision to write a short brief for someone building the first version. Volunteers will share one tablet at the counter. Help me settle what they need to record during pickup. Save the brief in docs/brief.md.

The brief might record that the volunteer selects a tool and a borrower, and that the next volunteer must be able to find the loan after reopening the app. A later idea such as overdue reminders can wait. If all you need is a decision, ask the narrower question: “$shape What information do we need at checkout to answer who has the drill?”

## Go from a brief to a first milestone with coordinate

In the same chat, “use the brief we agreed on” is enough. In a fresh chat, give the agent an accessible path. Add context the repository can't show, such as who can try the result. Choose the prompt that matches how far you want the agent to go.

**If you want to review a plan first:**

> $coordinate Read docs/brief.md. A volunteer can try the app at Saturday's pickup. What should we build first? Give me a short milestone plan and tell me what we could learn on Saturday. Stop after the plan.

Expect a plan in chat. When you're ready, “Build and verify the first milestone” is enough to proceed.

**If you're ready to build:**

> $coordinate The tool library app starts in this empty directory. Read the brief at [accessible note or file path]. Choose a first milestone a volunteer can try on Saturday. Tell me what it will deliver and how you'll verify it, then build and verify it. Recommend what comes next from what you learn.

This authorizes one milestone. The agent states the outcome and check, then proceeds. For example, it might record a loan, close and reopen the app, and check that the drill is listed against the right borrower. You get a result to try without having to request a ticket.

## Let the first trial change the next milestone

Suppose the loan survives the restart, but the volunteer points out that the library owns two identical drills. You learned that the app remembers a loan yet cannot tell the next volunteer which physical drill is available. Before building reminders, you might say:

> $shape At pickup we couldn't tell the two drills apart in the app. Both have numbered stickers. How should checkout and returns use those numbers, including for a loan that's already open?

Once the choice is settled, continue in the same chat:

> $coordinate Update the plan with that decision and build the revised milestone. Show that I can lend out one drill, leave the other available, and return the right one.

## Ask for tickets when work changes hands

A single agent can continue directly from the milestone. If two maintainers will work in separate runs, ask for a handoff when you need it:

> $coordinate One maintainer will update the inventory records and another will update checkout. Prepare tickets in docs/tickets/. Spell out what the two maintainers need to agree on and who will check the two-drill scenario end to end. Stop when the assignments are ready.

That request ends with saved assignments. To authorize delegated execution, say “$coordinate Delegate the ready tickets and verify the two-drill scenario when the changes come together.” For one assignment, say “$coordinate Implement and verify the inventory ticket at [path].”

## Start a small fix directly

> The availability list still shows a drill as borrowed after a volunteer records its return. Fix it and verify that the returned drill shows up as available.

If the agent discovers that some returned tools are awaiting repair, it checks the existing rules. If those rules leave the intended behavior open, it explains the choice and pauses the affected work. You can answer in place: “Keep tools awaiting repair unavailable. Resume the fix and check both an ordinary return and a return for repair.” The agent can use the reproduction it already has.
