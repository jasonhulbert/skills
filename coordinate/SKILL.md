---
name: coordinate
description: Organize work across milestones or owners, prepare assignments, or execute a requested ticket set.
disable-model-invocation: true
x-anthropic:
  disable-model-invocation: true
---

# Coordinate

Use the owner's request to determine how far to go. A planning request ends with a plan. A request for one ticket covers that assignment. Delegate only when the owner asks for delegated execution.

Start from the original outcome, current evidence, and any existing map or assignments. Judge whether one agent can hold the relevant context through implementation and verification. Recommend one run when it fits.

For a larger effort, keep the project-wide outcome and dependencies visible. Detail the milestones that can start now. For a project starting from scratch, choose an early experience someone can try, or a feasibility check when its result determines whether the project can proceed. Include setup in the work it enables. Sketch later milestones only far enough to guide direction and real dependencies. For a refactor, let compatibility during the transition guide the sequence. Revise affected entries as evidence arrives. Preserve existing milestone IDs, completed outcomes, and work in progress.

Before starting or delegating implementation, tell the owner what the current assignment or milestone will deliver and how you will verify it. Reference an existing ticket or milestone if it already states both. Proceed with authorized work immediately. A chat message is enough for unticketed work.

Within a milestone, run checks, correct issues, and use judgment on reversible choices. When a coherent outcome is complete and ready to try, report what you verified and bring together any questions where feedback would guide later work. Continue authorized work that makes sense across the plausible answers. If a consequential choice requires the owner's decision, explain the tradeoff when it first blocks progress. Pause only the work that depends on the answer.

Create tickets when separate runs or owners need assignments. A ticket can be a sentence stating the deliverable and how someone will recognize it. Add only constraints specific to that assignment. Put shared intent once in the manifest. Link directly to the original outcome within the designated workflow tree, or carry the essential owner wording when the next worker cannot access it. List dependencies only when an assignment needs another result to start. Name who will verify the combined result when all contributions are available.

Return a plan in chat unless a saved artifact is requested. For a file-based ticket set, use [Working with tickets](references/tickets.md). When executing directly from a milestone, try the result under the intended conditions where practical. If a required check is unavailable, explain what the available evidence establishes and what remains unverified.
