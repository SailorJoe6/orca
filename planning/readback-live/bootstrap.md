# Out-of-band planning discovery: contract and current coverage

## Required behavior

Automatically deliver the planning-reference instruction to every new project-agent session, including manual starts; do not rely on an optional skill being invoked. Read committed local planning objects, pin the revision per work item, refresh at the required boundaries, and recover actively with the coordinator if context is missing. No tracked locator, root instruction edit, `.gitignore` change or other process dirt may enter implementation branches.

This requirement is stronger than making a file available. Do not declare universal coverage from one provider preview, one manually supplied prompt, a shared directory, or a fresh terminal when native sessions use different account homes.

## Shared, non-versioned locator

The installed locator uses existing local Git configuration shared by the clone's worktrees:

```text
orcaPlanning.ref          refs/heads/JLanders/voice-planning
orcaPlanning.index        planning/readback-live/README.md
orcaPlanning.coordinator  current Orca planning-coordinator handle
```

These are local Git metadata, not files committed on an implementation branch. The current coordinator handle is runtime state and is not embedded in this public document. Obtain the actual values with `git config --get` from the target clone. A future coordinator handoff must update the route and the native monitor target.

Resolve the ref to a full commit and read the index with `git show <commit>:<index>`. Never merge or check out the planning branch in the worker's implementation worktree merely to read it. Local committed content is authority; publishing to the fork is backup/distribution, not a prerequisite for each local reader.

## Existing Orca features inspected

- **Worktree shared paths:** app metadata (`Repo.symlinkPaths`), sourced from the primary checkout at creation. Ordinary sources may become independent APFS copies on macOS, so copying mutable planning documents is not synchronization.
- **Git local exclusions:** common `info/exclude` is outside the checked-out tree. It can protect an untracked local helper from ordinary staging without changing `.gitignore`. It cannot hide a modification to a tracked file, and is not permission to force-add helpers.
- **Project instructions:** the inspected `instructionsPath` consumer injects context for project-bound bots/workers. It is not demonstrated as a general loader for arbitrary manually opened coding sessions.
- Current root `AGENTS.md` is tracked. Do not modify, replace or conceal a local edit to it.

## Provider research

Read-only source/documentation research plus installed CLI help established the following surfaces. This research table is **not a verified launch matrix**; see [actual deployment evidence and limits](deployment.md) for what was subsequently configured and demonstrated.

| Family         | Candidate supported surface                                             | Important limitation                                                                                                                                                                     |
| -------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Prime Agent    | User `AGENTS.md`, user append file or automatic extension               | Effective agent home can vary. Offline `prime-agent prompt` verifies file content, not extensions. The inspected Orca registry establishes a terminal profile, not native Prime support. |
| OMP            | User sticky `RULES.md`, additive context or automatic extension         | Native Orca supplies an explicit append flag, overriding discovered append files. Named/account homes differ; task subagents drop ordinary `AGENTS.md` but retain sticky rules.          |
| Claude / Teams | User rules or startup hooks in each effective configuration source/home | Native account provisioning and Teams differ from one shell-default launch. Preserve upstream context; do not introduce a local override that suppresses it.                             |
| Codex          | User `AGENTS.md` or reviewed/trusted lifecycle hook                     | Native account mirroring includes AGENTS.md but not every override/root-hook filename. Resumed threads may retain their original instructions.                                           |
| Gemini         | Global GEMINI.md in each effective home; per-turn hook where supported  | Do not assume SessionStart executes in native ACP. Home/account scoping and actual startup delivery need verification.                                                                   |
| Cursor         | Always-applied workspace `.cursor/rules/*.mdc`                          | This is the established native route. An out-of-workspace global instruction route for the installed CLI/ACP profile is not established. File must exist before session opening.         |

Installed `cursor-agent --help` exposed no append-system/instruction-file option. That is not proof no hidden/new capability exists, but it does not justify promising one. Source shows native Cursor reads workspace rules during session opening; editor-global rules or hooks are not evidence of equivalent CLI/ACP coverage.

Primary references include the installed Prime documentation, version-matched OMP 19.8.14 documentation, [Claude memory](https://code.claude.com/docs/en/memory), [Claude hooks](https://code.claude.com/docs/en/hooks), [Codex instructions](https://developers.openai.com/codex/agent-configuration/agents-md), [Codex hooks](https://developers.openai.com/codex/hooks), and [Gemini context](https://geminicli.com/docs/cli/gemini-md/). Actual installed launch behavior and Orca account binding take precedence over assumptions from a different release/editor.

## Rollout status and decision boundary

The first publication established the reference without installing every adapter. Subsequent owner-approved installation, scoped Prime/OMP/Codex evidence and structured scope/missing-reference controls are recorded in [the deployment report](deployment.md). Unavailable clients and unverified modes remain explicit gaps; the universal startup guarantee is **not certified**. Owner decision 11 keeps their client setup separate while accepting completion of this deployment stage; it does not waive the original guarantee.

Owner decision 10 approves untracked, locally excluded provider-reference files physically inside worktrees. This preserves the no-tracked-dirt boundary: no tracked `.gitignore`, root instruction or code changes, and never force-add the references. The maintained [bootstrap instruction template](tools/bootstrap-instructions.md) points to committed Git objects, not mutable plan copies.

Use the existing primary-checkout `.worktreeinclude` mechanism, itself locally excluded and untracked, to copy the provider references at new Orca worktree creation. Add only its exact helper paths to common Git `info/exclude`; preserve any existing local settings. Backfill existing worktrees explicitly without overwriting user-owned or tracked files. Global provider context can carry the same repository-conditional reference where the harness supports it.

This permission is not proof of installation or universal runtime delivery. Validate each normal supported launch/profile path; report actual gaps instead of inventing an API or changing Orca product code.

## Completion evidence required

- Correct planning commit/index observed without an explicit plan-bearing test prompt.
- Primary checkout, existing implementation worktree, fresh/manual-equivalent session and nested cwd covered as applicable.
- Each installed supported family and effective native/terminal/account mode reported separately; unavailable/untested is not passed.
- An unrelated repository does not receive operative project instructions.
- Missing/wrong context pauses product changes while enabling diagnosis and coordinator repair; no stale untracked fallback.
- Existing sessions receive the update at safe boundaries; launching a new process does not prove old ones refreshed.
- Implementation branches have no tracked instruction/configuration/ignore modifications or planning history introduced.

Keep raw prompts, credentials and transient account state out of the public branch. Report only scoped sentinel/revision results and actual limits.
