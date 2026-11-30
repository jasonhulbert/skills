---
name: map-it
description: The user will invoke this skill to map a large vision into bounded milestones, revise an existing map when requirements or findings change, or add work discovered during a milestone.
disable-model-invocation: true
x-anthropic:
  disable-model-invocation: true
---

# Map It

Sketch the map before following a path. The map shows how milestones connect and keeps each path oriented toward the larger vision. It provides enough direction to choose the next path while leaving room to redraw what lies ahead.

An optional step after `vision`. Each milestone is a path through `follow-the-path`, an optional `spec`, and implementation. Milestones are the default unit of implementation.

## Operating Context

Plan for local development and verification where practical. Do not make deployment of unfinished work a routine dependency between milestones. Deployment execution and changes to shared environments require user authorization. Do not require production data, metrics, or user research unless requested.

## Establish context

Read the vision, available context, and intended operating conditions. Ask only critical questions needed for a credible draft. Skip initial questions when the context is sufficient.

For a new map, if the whole vision fits one focused decision process and one coherent spec, recommend going directly to `follow-the-path`.

## Artifact boundary

Use relative links only to workflow artifacts in the designated workflow directory tree, defaulting to the artifact's destination directory. Exclude codebase and outside references, including plain-text paths. Do not widen the boundary or copy sources to bypass it. Resolve links for the final location; omit them while that location is unknown.

Inspect sources as needed. Retain only conclusions affecting milestone outcomes, scope, dependencies, constraints, or questions. Revise existing fields. Do not add research or execution reports, including companion files.

## Reorient an existing map

When re-invoked against a map, read it alongside new requirements, findings, and milestone progress. Identify what remains valid and what changes the work ahead. Resolve conflicts that block a credible revision.

If the user only wants to add work found during a milestone, use [Add discovered work](#add-discovered-work) instead.

Revise affected paths or replace them when their boundaries no longer fit. Preserve completed outcomes and account for work in progress. Update dependencies, shared questions, assumptions, and the next path.

Keep IDs for continuing milestones. Give replacement paths new IDs and identify which they replace. Repair references and flag downstream decisions, specs, or tickets that need review.

Present the revised draft with a brief explanation of what changed and why. Use the same refinement and resolution process below.

## Add discovered work

When the user brings work found during a milestone, add it without re-planning the map.

Work out milestone progress from the map, related decisions, specs, tickets, and the codebase. If you cannot find these documents or they do not show clear progress, ask the user which milestones are done. Ask only what this evidence does not settle.

Place the work where it fits. Unfinished scope of the current milestone stays there, so that milestone does not claim done too early. Work that fits an upcoming milestone widens it. Work outside the vision goes to the user to decide. Only remaining work becomes an emergent milestone. Size it like any milestone and name it with the template's ID pattern. Record its effect on the outcome and source milestone ID in the affected entry.

Switch to full revision when the work changes other milestones' boundaries or a widened milestone breaks the sizing guidance.

Present the proposed change. After approval, edit the map in place. Change only the affected milestone entries and overview rows, dependencies, workflow references, shared questions, assumptions, and next path. Flag affected decisions, specs, or tickets.

## Draft the map

Map the full vision using [references/output-template.md](references/output-template.md).

- Prefer usable behavior. Allow enabling milestones that produce a needed capability. Use a discovery milestone only when a consequential question cannot be answered during implementation. Name the question and the decision it will produce.
- Size each milestone for one focused decision process, one coherent spec, and ideally one implementation run. Split independent problems hidden under one outcome. Combine fragments that only make sense together. A milestone that does not fit one implementation run can be split into tickets later.
- Prefer fewer, larger milestones when they stay coherent. Every split adds a seam that someone must integrate and polish.
- Distinguish required dependencies from preferred order. Milestone boundaries need not match eventual releases.
- Mark later scope provisional where earlier work may change it.

## Handle shared decisions

Resolve implementation choices only when needed for credible milestone boundaries or sequencing. Include deployment and transition feasibility when they affect those decisions. Leave other choices to `follow-the-path`.

Assign each shared question to a milestone. Identify dependent milestones and when they need the answer. Record working assumptions and revisit triggers. Carry inherited constraints and unresolved responsibilities into each affected milestone.

## Refine and resolve

Present the draft, then ask one or two focused questions at a time. Recommend an answer with brief rationale and relevant tradeoffs. Prioritize changes to scope, dependencies, sequence, and what each milestone delivers.

Update the map as answers arrive. Use common words, consistent terms, and one idea per sentence. Keep discussion and superseded proposals outside the artifact.

Resolve the map when it covers the vision, follows the sizing guidance, and states each milestone's finished outcome and verification needs. Dependencies must have no unresolved cycles. Open questions must have owners and remain answerable before dependent work needs them.

No open question may block credible boundaries or sequencing. Later milestones may remain provisional. If interrupted, preserve the draft and identify blockers.

## Save and hand off

Drafts may be saved to a temporary directory on the user's machine. At resolution, ask for a permanent destination unless the user already specified one.

Save resolved revisions to the supplied map unless the user chooses another destination.

Save using the template. Recommend the next milestone by dependency. Preserve the intent, boundaries, and decisions needed for `follow-the-path` without the conversation. Continue downstream only when requested.
