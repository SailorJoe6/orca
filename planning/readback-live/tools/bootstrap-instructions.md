<!-- ORCA_READBACK_PLANNING_BOOTSTRAP_V1 -->

# Local Orca planning bootstrap

This is agent workflow configuration, not product source. Materialized copies must stay untracked and locally excluded on implementation branches. The versioned template belongs only on the planning branch.

## Repository scope

Apply this block only when the current Git clone has `orcaPlanning.ref` configured, or its remotes identify `stablyai/orca` or `SailorJoe6/orca` on GitHub. Ignore this block entirely in unrelated repositories. Read the canonical index to determine the task's relevant feature scope; do not impose Readback/Live product requirements on unrelated work.

## Mandatory startup

Before product-changing work:

1. Read `git config --get orcaPlanning.ref`, `git config --get orcaPlanning.index`, and `git config --get orcaPlanning.coordinator` from the current clone.
2. Resolve the configured local ref to its full commit ID with `git rev-parse --verify <ref>^{commit}`. Record that planning pin for the work item.
3. Read the committed index with `git show <pin>:<index>`, then read its operating agreement and the documents relevant to the task from that same Git revision. Do not read mutable scratch copies as authority or merge/check out the planning branch into this worktree.
4. Continue to follow the repository's existing tracked agent instructions. This block adds a planning reference; it does not replace those instructions or grant new product/runtime permissions.

The established planning ref is `refs/heads/JLanders/voice-planning`; the index is `planning/readback-live/README.md`. These identify the expected source for diagnosis if metadata is missing, not permission to invent a different authority. Only committed local planning content is authoritative; uncommitted edits are drafts. Orca/Pocock remains authoritative for live work status.

Pin per work item. Refresh and review relevant changes between work items and before commits, pushes or PRs. A planning commit is not approval of unresolved proposals. Do not rewrite or merge planning history into product contributions.

## Missing context and coordination

If required context cannot be loaded or validated, pause product changes but actively diagnose and repair within existing authority. Use the original worker/coordinator channel or the configured planning coordinator. Do not silently substitute old local files, change authentication, run product model/media probes, or give up without reporting the concrete issue. Resume product work after validating the required canonical revision.

One planning coordinator owns canonical planning commits. Send findings/proposals through Orca; do not independently commit into that worktree or stage someone else's changes. Existing implementation ownership, owner freezes, permissions and personal-identity restrictions remain in force.

## Clean implementation branches

No tracked locator, `AGENTS.md` edit, `.gitignore` edit, planning history or local tracker setup belongs in an implementation PR. Keep local provider references excluded through shared Git-local metadata. Never force-add them or conceal tracked changes with index flags. Normal user-facing product documentation is distinct from agent-process artifacts.
<!-- END_ORCA_READBACK_PLANNING_BOOTSTRAP_V1 -->
