# Source preservation and consolidation record

This branch is the versioned planning home. Original inputs remain intact during cutover; do not silently treat the old files as parallel current authorities.

## Preserved source contracts

- `spec.md`: copied from the approved working `.scratch/conversational-voice/spec.md` in worktree `voice-planning`, with only private machine-path and provider-audit metadata sanitized for public planning. Product requirements and coverage remain unchanged. Retaining this filename preserves the ten slice files' original `../spec.md` links without altering their contents.
- `slices/01–10`: copied from that worktree's published `.scratch/conversational-voice/issues/` files. Preserve exact titles, declared blockers, story/proof references and approval history.
- `decisions/lifetimes.md`: copied from `docs/adr/0001-separate-live-voice-from-response-lifetimes.md` in that worktree.
- `glossary.md`: copied from that worktree's `GLOSSARY.md`.

Source approvals: combined content item 49 e628; exact ten-slice breakdown/blockers item 53 e643; narrow first-activation amendment item 54 e1073/e1074. Historical headers do not supersede later owner authorization of this planning-publication/bootstrap workflow, or become current execution status.

## Consolidated coordination material

- `contributions/pr-map.md`: current four-group map from research worktree `readback-live-upstream-interest` `.tmp/readback-live-pr-map.md`; planning links made relative and local unpublished code references identified as inspection provenance.
- `upstream/research.md`: bounded upstream research/deduplication report from `.tmp/upstream-readback-live-interest.md` in that worktree. Its dated findings are snapshots, not a claim of current merge states.
- `upstream/published-comment.md`: owner-edited coordination Markdown that was posted as SailorJoe6; screenshots mirrored under `upstream/assets/` for portability. Source is the linked GitHub comment if subsequently edited there.
- `workflow.md`: the nine-answer workflow interview in the owner conversation. It records confirmed decisions, not a new product authorization.
- `decisions/current-direction.md`, `future-direction.md`, evidence/monitor guides: consolidate direction and boundaries previously split between chat, planning files, research and runtime records. Recommendations not yet approved as product requirements are labeled accordingly.

## Historical and unavailable material

The original combined-spec attachment remains in Orca session-attachment storage and differs from the later approved planning copy. It is historical input, not a second current specification.

Earlier `/tmp/orca-readback-live-ticket-index.md`, `/tmp/orca-readback-live-ticket-publication-report.md` and `/tmp/orca-readback-live-approved-tickets.zip` did not exist during the consolidation inventory. Their absence does not erase the ten preserved source files or approvals. Do not build runtime discovery on temporary exports.

The old HTML post preview was not maintained after the owner edited Markdown and is not copied as current documentation. App-managed chat history, Orca/Pocock work records, automation configuration and its private deduplication checkpoint remain in their normal stores. This branch documents their roles without pretending to replace those systems or publishing raw runtime state.

No original source was removed or rewritten by this consolidation. Private operational originals remain in their normal stores. Public planning excludes private account identities, machine paths and auth details; public GitHub handles, code revisions and non-secret interface requirements are retained. The local unpublished consolidation commit is amended before pushing when sanitization is needed, so private metadata is not left in public history. Subsequent retirement requires safe consumer redirection and preservation, not an indiscriminate scratch-directory cleanup.
