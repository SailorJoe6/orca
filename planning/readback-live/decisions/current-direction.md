# Current product and contribution direction

## Owner-set direction

- Contribute useful core Orca Readback/Live behavior upstream; do not require that the existing implementation branch land unchanged.
- If upstream selects another foundation, port valuable behavior or missing pieces to the accepted direction. Do not depend on unmerged proposals merely because their feature lists overlap.
- Readback of existing written replies is independent of microphone capture and Live. Retain generated reply audio for replay, preserving the original answer.
- Bot Chat is normal conversation Chat. Its coverage belongs with the same feature, not a later bot-specific voice engine or UI.
- Much of slices 01–04 already exists in owner UAT. Preserve that integrated delivery unit and its later fixes as the starting contribution boundary; do not reconstruct four older partial states merely to match ticket numbers.
- Candidate submissions: desktop Readback (01–05), paired Readback (06), desktop Live (08–09), paired Live (10). Slice 07 is prerequisite evidence. These are candidate extraction groups, not readiness claims or maintainer commitments.
- Keep Live and later audiovisual/computer-use work separate from the initial Readback contribution. No fabricated Live screenshots: Live was not implemented in the demonstrated work.

## Upstream coordination

The approved coordination comment is [#15817, comment 8077784396](https://github.com/stablyai/orca/issues/15817#issuecomment-8077784396), authored by SailorJoe6. Treat its scope questions as questions, not approval. The repository contribution rules favor focused, issue-linked changes and may adapt/reimplement community work with credit.

Closely related work includes #78794, #79274, the #41705 native Live foundation and follow-ons, #78860, #75371 and **#33850**. The latter is genuine conversational STT/agent/TTS work, not merely dictation. Compare actual implementations and authority/ownership contracts before extracting ours. See the [map](../contributions/pr-map.md) and [bounded research](../upstream/research.md).

GitHub publication must use SailorJoe6. The fork is origin and stablyai/orca is upstream; GitHub CLI defaults to the upstream repository for PRs/issues. Configuration is shared across this clone's worktrees, not stored by the planning branch.

Owner operational decision e2799, relayed by Matt: Codex subscription operations must use the owner's personal identity, not a work identity. Exact account identifiers, machine paths and authentication details stay out of public planning. This records the restriction, not authorization for new provider calls or a fresh claim that any environment is ready.

## Preserved boundaries

The specification, published slice acceptance and lifetime ADR remain the product contracts. The later workflow decisions authorize planning publication and bootstrap configuration, not arbitrary product implementation, model/media calls or a revised provider entitlement route. Do not turn code presence, a document commit or a local test into an owner decision.

The preserved sources contain a historical wording discrepancy: the combined spec still labels unconfigured Off as proposed, while published slice 01 explicitly cites it as the e628-approved baseline and the ten-slice publication cites later owner approval e643. This consolidation does not change the default or undo accepted behavior. Use the actual owner approval/work records and published acceptance to resolve historical markers through the coordinator; do not reopen settled choices or change working code based solely on an old draft label.

UI screenshots are seeded/sample-data captures of actual implemented Readback controls/settings. They do not establish sound, remote or device behavior. Provider feasibility and platform/physical-client evidence remain separate proof obligations. No acceptance gate is waived by grouping PRs.
