# Daily upstream coordination monitor

Orca automated task: **Daily Readback upstream coordination check**. Local task ID at setup: `22c7b38a-1145-4718-a4f2-927b1e793df5`.

- Daily at **09:00 America/Los_Angeles**, with 12-hour missed-run grace.
- Existing primary Orca checkout, fresh default Prime Agent session; no temporary worktree per run.
- Target: [our SailorJoe6 comment](https://github.com/stablyai/orca/issues/15817#issuecomment-8077784396), exact comment ID `8077784396` in stablyai/orca issue 15817.
- Read-only authenticated GitHub APIs; complete pagination and edited/new human replies. Do not switch authentication or use computer control.
- Consult meaningful state/decisions on #78794, #79274, #41705, #78860, #33850 and #75371 as relevant. No broad repeat of the research survey.
- A substantive request, explicit scope/foundation decision or relevant merge can require owner action. Reactions, review-bot traffic, assignments, pushes and updatedAt alone are not approval. Silence means wait, not an invented deadline.
- Actionable findings/new blockers are privately routed to the designated planning coordinator; routine no-change outcomes remain in automation history. No public posts, reactions or repository changes.
- Deduplicate alerts and preserve undelivered findings in a private local checkpoint. Runtime checkpoint and routing identifiers remain in Orca/local storage, not this public planning branch.

The live task definition is app-managed. Inspect it with the installed Orca CLI and verify the target rather than recreating another task. A coordinator handoff must update the task's private reporting route and preserve pending notices. A saved schedule is not an end-to-end notification delivery test.

This runbook records the intent/configuration. It is not a second execution log, and does not claim that any later automatic run succeeded.
