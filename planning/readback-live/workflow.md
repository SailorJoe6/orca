# Agent operating agreement

Owner decisions from the planning-workflow interview, 2026-12-26. These supersede earlier workflow assumptions, not the feature acceptance contract. The owner authorized execution of documentation consolidation/publication followed by out-of-band bootstrap rollout.

## 1. Canonical reference

Committed content on local branch `JLanders/voice-planning` is authoritative. Uncommitted edits are drafts. Its public backup is the same branch on `SailorJoe6/orca`; the owner accepts that branch being public. Local authority does not wait for each push. Never infer approval from a commit: draft/proposed product choices remain draft/proposed until approved in the work records.

## 2. Automatic discovery

Every new project-agent session, including manually opened sessions, must automatically receive the planning-reference instruction. File availability and optional skill discovery alone do not prove this. Verify each supported installed agent family and applicable native/terminal launch path; unsupported modes are explicit coverage gaps, not silent exceptions.

Implementation worktrees must have no tracked locator, modified `AGENTS.md`, `.gitignore` edit, workflow config or planning history introduced for this purpose. Configuration may live in Orca metadata, common Git-local metadata, or project-scoped harness/user configuration outside tracked implementation files. Do not hide edits to tracked files with `assume-unchanged` or `skip-worktree`. Never force-add a local-only bootstrap artifact to a code branch.

Owner decision 10 (2026-12-27) additionally permits provider-specific reference files to exist physically inside a worktree **only as untracked, locally excluded configuration**. Their source/reference is maintained outside implementation history, shared `info/exclude` protects ordinary staging, and force-adding is forbidden.

Owner decision 11 (2026-12-27) accepts completion of this installation-and-available-profile verification stage with its demonstrated coverage recorded. Remaining client updates/sign-in and subsequent verification are separate work. The universal-startup requirement stays open for unverified modes, **not waived or declared complete**. See [deployment evidence and limits](deployment.md); do not change accounts, upgrade clients or infer new product/runtime authority from this stage's completion.

Existing Orca/Git features and project-scoped out-of-band agent configuration are allowed. An Orca product-code change needs separate owner approval. Do not manufacture a new product feature or unrelated global behavior to satisfy this setup.

## 3. Planning ownership

One designated planning coordinator integrates and commits canonical updates. Other agents send findings/proposals through Orca; they do not independently edit/commit the canonical planning worktree or stage another agent's files. Resolve the coordinator through out-of-band runtime metadata, not a stale hard-coded public session identifier.

This coordinating chat owns the initial consolidation/rollout. Matt remains informed through the original research worker/supervisor channel and retains his existing implementation responsibilities. A handoff must update the coordinator route and monitor reporting target and preserve pending reports. Never redirect to an arbitrary active agent when the intended recipient is unavailable.

## 4. Revision refresh

Pin a full planning commit for each work item. Refresh at work-item boundaries and before commits, pushes or PRs. Review relevant changes before proceeding; do not silently alter requirements mid-operation. Explicit current owner instructions still take precedence. State the planning revision when reporting decisions/evidence that depend on it.

## 5. Failure and recovery

If required context cannot be loaded or validated at startup or a mandatory refresh checkpoint, pause product-changing work. Continue read-only diagnosis, preserve current work, contact the planning coordinator, and repair what is authorized. Examples include locating the correct clone/ref, correcting an out-of-band locator, or recovering a missing context adapter. Changes to credentials, product code or agreed policy require their own permission.

Do not just stop and give up. Do not substitute untracked copies, invent success, or weaken the bootstrap requirement. Resume product work only after the required canonical revision is validated. Preserve pending reports until delivery is confirmed.

## 6. Routine updates and publication

The coordinator may commit and push coherent validated updates recording agreed decisions and verified findings without per-update approval. Changes to agreed scope or policy still require the owner. Publish only curated planning material, not credential files, raw microphone recordings, secrets, unrelated artifacts, vendor trees or indiscriminate debug dumps.

Use selective commits scoped to this planning directory, preserving unrelated staged/unstaged changes. Verify branch, diff scope, GitHub identity `SailorJoe6`, and fork destination before publication. Run the repository-required changed-file check before pushing; never bypass hooks. Do not publish a code/prototype branch merely to back up planning documents.

## 7. Live work status

Orca/Pocock work records remain authoritative for live task status, work dispatch and the underlying owner acceptance/evidence records. This branch owns requirements, decisions and sourced milestone summaries. Historical ticket snapshots are not live status. Do not create a second competing task tracker in Markdown or generate a commit for every transient state change.

## 8. Consolidation and rollout order

1. Establish the canonical planning index and curated documents on the planning branch.
2. Validate content, relative links, source preservation, requirements/dependencies and publication hygiene; commit/push only this branch to the fork.
3. Configure the out-of-band reference and startup delivery using allowed existing mechanisms.
4. Test fresh/manual-equivalent sessions, existing-session refresh, missing-context recovery, project scoping and zero tracked implementation dirt.
5. Update existing sessions at safe boundaries; do not interrupt unrelated work or silently change their pinned requirements.
6. Record coverage and concrete gaps; notify the owner and Matt on the existing channel. Do not declare universal coverage until proved.

Preserve original documents during cutover. Retire redundant copies only after consumers are redirected and their preservation/cleanup is explicitly safe. No new Git-tracked process files belong in implementation PRs.
