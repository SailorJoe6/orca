# Planning-bootstrap deployment and verification

Snapshot: 2026-12-27. This is a sourced rollout milestone, not a replacement for live Orca/Pocock status or an authorization to change clients/accounts.

## State

**Configuration is installed. Universal runtime certification is NOT complete.** Prime/OMP/Codex instruction loading was demonstrated; unavailable client/authentication modes and an inconclusive control are listed explicitly below. Do not turn file presence or one profile's success into approval for every installed client.

The maintained source template was committed at `020740fb09256a86c34707d4b2690767f5f43b2c`. Materialized files contain the stable reference and guardrails, not copies of mutable feature plans. Their Git metadata resolves the latest committed local planning branch; agents pin that revision per work item.

## Installed configuration

| Surface                     | Installed mechanism                                                                                                                                                                                                                             |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shared clone metadata       | `orcaPlanning.ref`, `orcaPlanning.index`, `orcaPlanning.coordinator` in common local Git configuration. Runtime coordinator identity stays outside this public branch.                                                                          |
| Ordinary staging protection | Exact helper paths in common Git `info/exclude`; no tracked `.gitignore` edit.                                                                                                                                                                  |
| Existing worktrees          | Three local reference files backfilled in all 26 then-current worktrees: `.omp/RULES.md`, `.claude/rules/orca-readback-planning.md`, `.cursor/rules/orca-readback-planning.mdc`. Existing target/tracked conflicts were checked before writing. |
| Future Orca worktrees       | An untracked, locally excluded primary `.worktreeinclude` lists those exact three files. Native creation was tested with setup skipped, not a custom sync daemon.                                                                               |
| Prime Agent                 | Repository-conditional block appended to the existing user AGENTS.md; previous user instructions preserved and not copied into public planning.                                                                                                 |
| Codex                       | Repository-conditional user AGENTS.md; no account or credential changes.                                                                                                                                                                        |
| Gemini                      | Repository-conditional user GEMINI.md; no account or credential changes.                                                                                                                                                                        |
| Daily monitor               | Existing Orca automation launch prompt now requires reading committed canonical context before its bounded read-only check. Schedule and no-public-write constraints preserved; saved configuration verified, no extra manual run claimed.      |

Global provider instruction files carry a repository-conditional block. They are not executable repository filters: unrelated projects are instructed to ignore that block, and their full feature plans are not imported. Intentional flags disabling context/rules and unconfigured custom homes/profiles are not proved by these checks.

## Demonstrated evidence

| Case                      | Observation                                                                                                                                                                                                                       | Scope/limit                                                                                                                                                                  |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shared reference          | Four existing worktrees resolved the same committed index/coordinator through Git-local metadata. An implementation worker independently resolved the locator and asked/refreshed its pin.                                        | This is reference/existing-session evidence, not universal fresh-start proof.                                                                                                |
| Fresh Orca worktree       | Normal creation from upstream/main, setup skipped: all three references copied byte-for-byte; helpers ignored/untracked; tracked diff and ordinary untracked status empty; planning history not an ancestor. No dependency setup. | Demonstrates native ignored-file copying and clean contribution-branch separation.                                                                                           |
| Prime Agent               | Actual offline prompt builder contained the marker and canonical index in primary, implementation, nested cwd and fresh worktree cases.                                                                                           | No model request; file-based context verified, not extension hooks or every relocated user home.                                                                             |
| OMP loader                | Real RPC get_state included sticky rules at primary and nested cwd with an explicit append prompt, no tools/skills/session/title.                                                                                                 | Demonstrates append precedence does not suppress the rule. No model request in these loader checks.                                                                          |
| OMP native chat           | A fresh manually-equivalent chat returned the exact bootstrap marker, planning index and branch from automatic instructions, without those values in the test prompt.                                                             | Instruction delivery proved; the tool-free provenance question did not itself read the full planning contract or prove every later behavior.                                 |
| Codex loader              | Actual debug prompt-input contained the marker/index in primary and implementation worktree.                                                                                                                                      | No model request; normal default home/config surface.                                                                                                                        |
| Codex native chat         | Fresh native chat returned the exact marker, index and branch from automatic instructions without an explicit plan-bearing value in its test prompt.                                                                              | Instruction delivery proved for this available native path, not every historical resumed thread.                                                                             |
| Missing reference fixture | A read-only Codex readiness probe in an isolated matching-repository fixture completed, reported missing/unavailable context and recovery/coordinator terms, and left the fixture unchanged.                                      | Sampled advisory readiness response only. No repair was performed because the probe prohibited mutation; this is not a hard write-security gate or universal behavior proof. |
| Post-probe hygiene        | Fresh worktree retained an empty tracked diff and ordinary untracked status after probes; provider references remained excluded.                                                                                                  | Existing unrelated edits in other worktrees are not asserted absent or modified.                                                                                             |

The automatic instruction marker is `ORCA_READBACK_PLANNING_BOOTSTRAP_V1`. Probe prompts did not supply the actual marker, branch or index values. No product implementation, voice/media experiment or auth-route change was requested by these probes.

## Blocked or unverified coverage

- **Claude / Claude Agent Teams:** terminal startup did not yield a verifiable provenance response and emitted authentication-related diagnostics. A native Claude follow-up was accepted but did not yield a verifiable assistant answer within the 60-second wait. The two profiles share Claude rule loading; no real team was created and teammate startup was not certified. Root cause of the native non-response was not independently established.
- **Gemini:** installed CLI `0.27.3` is below Orca's native-chat minimum `0.68.0`, so that launch was refused before creating a session. The terminal probe exited with an authentication prerequisite. The global context file is configured, not runtime-certified in this environment.
- **Cursor:** installed CLI `2025.11.06-8fe8a63` is below Orca's native-chat minimum `2026.10.21`, so that launch was refused before creating a session. The terminal probe exited with an authentication prerequisite. The always-applied workspace rule is configured, not runtime-certified here.
- **Unrelated-repository model control:** the isolated control timed out at its 45-second bound; a response event existed but the retained summary did not establish the expected scope result. Treat this as **inconclusive**, not passed. The fixture remained unchanged.
- **Other hosts/custom modes:** SSH/WSL, deliberately disabled instruction discovery, arbitrary new profile roots and historical resumed-thread instruction retention were not certified. They require their actual effective configuration and scoped evidence; no availability is inferred from this Mac's files.

No login, credential extraction, account switch, client upgrade, provider/model fallback or product-code modification was used to force a pass. These prerequisites/gaps must be resolved or explicitly scoped by the owner before claiming the original universal-startup guarantee complete.

## Existing sessions and ownership

Existing sessions are updated at safe boundaries through their established Orca coordinator channels. Do not reopen retired workers, interrupt frozen UAT, transfer implementation ownership or authorize new runtime/inference/account checks merely to announce this rollout. A currently running process is not proved refreshed just because files appeared on disk.

The planning coordinator retains the planning/research/qualified-validation resources until separately released. The additional read-only bootstrap probe is a coordinator-created test resource, not a product branch; cleanup still uses normal ownership/preservation checks. No release of protected original tools, app/assets/profiles or another consumer is implied.

## Operator/toolchain safety

The planning session qualified its own operator binding to stable tools with the existing stock direct gate. This did not release another actor's old Node/pnpm backing. Private locations and exact operational receipts remain in native work records.

Do not borrow a prepared node_modules tree through a symlink. Ordinary pnpm invocation can perform automatic dependency verification/installation before the requested script and rewire workspace links. Use a complete independent graph qualified by its actual recovery/implementation owner; do not patch one link in isolation.

For changed planning inputs, use the implementation-coordinator-qualified independent validation context, explicit stable Node plus stable tools PATH, and the stock `config/scripts/preflight/changed-checks/check-changed.mjs --base=upstream/main --force`. Identify normal hook prerequisites before publication. No pnpm exec/install, lifecycle suppression, guessed checker, hook bypass or pass transfer to changed inputs is authorized by this report.
