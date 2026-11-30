# Working with tickets

For a saved set, put shared intent, links, dependencies, and status in an adjacent `manifest.md`. Give each ticket a stable ID and a descriptive filename such as `001-import-preview.md`. Link it under a manifest heading and put a plain `Status: Pending` line immediately below the heading. The ticket needs only its title and assignment. Tell a fresh worker to read the adjacent manifest. Existing sets with status in both places keep matching lines below the ticket title and manifest heading.

When running a ticket, read its source and check its prerequisites against the workspace. Keep one writer responsible for status. During delegated execution the coordinator owns it. For individual execution the implementer owns it. Use `In Progress` when work starts or resumes, `Blocked` when a prerequisite prevents progress, and `Complete` after verification. Reconcile stale or partial status updates with evidence before scheduling dependents.

For delegated work, give each worker the assignment, the original intent, accepted dependency outcomes, and a clear workspace boundary. Isolate or sequence overlapping edits. Have the worker report its result, evidence, and any blocking decision. Inspect the integrated changes and verify the outcome yourself before accepting the ticket.

When a finding invalidates an assumption, hold affected work and continue independent assignments. Resolve factual questions from available evidence. Put unresolved owner choices to the owner with their practical consequences. On an answer, resume the affected work from its current state. Flag any later assignment that needs revision.

When running the whole set, use the combined result as its intended user would. Include compatibility through any required transition. Correct in-scope gaps before closing the set. For an individual assignment, verify its outcome against its accepted prerequisites. Report the outcome, the evidence, and any remaining blockers or deferred release checks. Use local or authorized services for verification. Deployment and changes to shared environments require authorization.
