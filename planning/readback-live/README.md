# Readback and Live — canonical agent planning

This directory is the shared project memory for Orca Readback and Live contributions. It belongs on **`JLanders/voice-planning` in `SailorJoe6/orca`**, not on an implementation PR branch. Publishing this planning branch is owner-approved; do not merge its history into upstream contributions.

## Start here

1. Read [the operating agreement](workflow.md), [bootstrap contract](bootstrap.md) and [deployment evidence/limits](deployment.md). They govern discovery, authority, ownership, updates and recovery; installed configuration is not universal runtime certification.
2. Read [the four-group contribution map](contributions/pr-map.md) and [the scope/decision guide](decisions/current-direction.md).
3. Read the relevant [specification](spec.md), [implementation slice](slices/README.md) and [lifetime ADR](decisions/lifetimes.md) for your work.
4. Obtain current task status and acceptance records from Orca/Pocock. The versioned documents contain requirements and sourced summaries, **not a second live task tracker**.
5. Consult [evidence navigation](evidence/README.md), [upstream research](upstream/research.md), [the coordination comment](upstream/published-comment.md), [future direction](future-direction.md), and [the monitor runbook](upstream/monitor.md) as relevant.

## Authority and revisions

Only **committed content on the local planning branch** is authoritative. Uncommitted edits are drafts. Resolve and record its full commit ID before product-changing work; read documents from that Git revision rather than merging or checking out this branch in an implementation worktree.

The same local Git clone shares refs and objects across its worktrees. These read-only commands work from any of them:

```sh
git rev-parse --verify refs/heads/JLanders/voice-planning^{commit}
git show refs/heads/JLanders/voice-planning:planning/readback-live/README.md
```

Once pinned, substitute the full commit ID for the branch ref in subsequent reads. Pin per work item; refresh between work items and before commits, pushes or PRs. A Git commit is not itself owner approval of an unresolved product proposal.

Missing/invalid context pauses product changes, **not diagnosis and repair**. Work with the designated planning coordinator; do not silently substitute stale scratch files. The out-of-band bootstrap must identify the coordinator without adding a tracked locator or `.gitignore` change to implementation branches.

## What is settled

- Readback without Live and later Live are separate capabilities. Normal bot Chat is not another voice product or duplicate pipeline.
- Existing integrated/UAT-tested desktop Readback is the starting contribution unit, not four artificially reconstructed ticket-shaped patches.
- Candidate groups: **A desktop Readback (01–05), B paired Readback (06), C desktop Live including bots (08–09), D paired Live (10)**. Slice **07 is required feasibility evidence**, not an automatic product PR.
- Grouping changes do not waive original acceptance, remote-host, platform, race, safety or physical-device requirements.
- Pending upstream PRs are coordination material, not code dependencies without an agreed upstream foundation. Prefer a merged foundation; adapt our behavior if upstream selects one.
- Implementation branches start from current `upstream/main`; the fork is `origin`. Verify `SailorJoe6` before GitHub publication. Never merge planning/prototype histories or local tracker setup into code PRs.
- No tracked planning locator, `AGENTS.md` edit, `.gitignore` edit, or other workflow dirt may enter implementation branches. Product documentation genuinely required by the feature is a separate matter.

## Snapshot versus current authorization

The specification and ten slice files preserve the approved source contracts and their historical headers. Their original publication-time restrictions and `ready-for-agent`/`UNPERFORMED` markers are **not current work status**. Later owner decisions in the operating agreement authorize planning consolidation, routine planning commits/pushes and out-of-band bootstrap setup. They do not authorize otherwise unapproved product implementation, provider/media experiments, credentials or paid fallbacks.

## Provenance and rollout

See [sources](sources.md) for original locations, approvals and known unavailable exports. Originals remain intact during migration; they are historical provenance, not competing authoritative planning copies after the committed cutover.

The canonical reference and out-of-band configuration are installed. [Deployment evidence](deployment.md) distinguishes demonstrated Prime/OMP/Codex loading and scoped controls from blocked or unverified modes. Owner decision 11 keeps client setup separate from this deployment stage. **Universal startup certification is not complete or waived.** Report concrete gaps without weakening the guarantee or modifying Orca product code without separate approval.
