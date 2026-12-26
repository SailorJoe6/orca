# Readback and Live: implementation-to-PR map

**Agent-facing planning document on the separate planning branch. Never merge its history into an implementation PR. This map does not create an upstream PR, change a ticket, or authorize provider/media/device calls.**

## Recommendation: preserve the UAT-tested delivery unit

The ten implementation slices are acceptance checkpoints, not ten mandatory public patches. The owner clarified that bot Chat is the same conversation Chat and that much of slices 01–04 is already present in the recent UAT. Those facts change the initial ticket-shaped packaging recommendation.

**Do not retroactively dismantle the integrated desktop Readback into four PRs merely to match 01–04.** Use the delivered feature and actual code seams as the starting point. Holding platform separation as the principal remaining boundary gives **four candidate product PR groups**, plus slice 07's required evidence gate:

| Candidate | Contribution                                                                                                                                         |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PR-A**  | Desktop Readback: response speech, summaries, personal inheritance, retained replay and eligible autoplay, including ordinary and bot conversations. |
| **PR-B**  | Paired browser/mobile Readback using the same feature and recording contracts.                                                                       |
| **PR-C**  | Desktop Live, including ordinary/bot conversations, safe controls and normal host behavior.                                                          |
| **PR-D**  | Paired browser/mobile Live for those same conversations.                                                                                             |
| **E1**    | Positive Live feasibility and lifetime-contract proof from slice 07; no automatic standalone product PR.                                             |

**Four groups is not a promise of four ready or inseparable patches.** Maintainer feedback, actual extraction work and a concrete independently useful change may justify further separation. Do not invent infrastructure PRs, hold back working bot coverage, or split off safety merely to obtain a round count. A maintained upstream result from E1 could merit a PR if useful; paperwork and private probes alone do not.

Remote execution host, bot identity and client device are different concerns. Bot identity is not a voice boundary. Any genuinely separate remote transport/storage work must be identified in the actual diff; it belongs with the feature unless a concrete, independently useful extraction warrants an agreed additional PR. All remote requirements remain required; none are marked already proved by this grouping.

## Explicit coordination target: #33850

[#33850 — Add multilingual voice conversations to Codex chats and terminals](https://github.com/stablyai/orca/pull/33850), by `kgr0831`, is directly related and remains **open/unmerged** in the refreshed read. It was already included in the upstream research and deduplication (G7/T9); it is not an additional eighteenth PR or a new effort to count. The short public coordination comment did not mention it.

- **PR-C overlap:** continuous voice input and spoken replies in an existing Codex conversation; no new agent session; interruptions, unsent-draft protection, ending capture while agent work continues, no historical replay on rejoining, and selected local/remote session routing. This is a conversational feature, not merely dictation.
- **PR-A overlap:** spoken existing-agent replies, local/client speech output and playback/lifecycle ownership. Its description explicitly says it does not add a per-message read-aloud button to other agent UIs, so its `Fixes #15817` link does not establish that it covers our independent retained-readback scope.
- **Different mechanism/scope:** the described implementation uses local or Scribe speech recognition, the existing Codex agent, and system or ElevenLabs synthesis. That STT → existing Chat → TTS design is not the native conversational-model/delegation route being considered for our Live iteration. It also covers selected Codex terminals and seven languages; the relationship is overlapping, not identical.
- **Retention distinction:** the author says raw voice recordings are not retained and history uses the existing text transcript. That statement alone does not establish whether generated reply audio is retained. The description does not establish our durable per-reply recording/replay contract; do not infer absence of output retention merely from “no raw voice recording.”
- **Evidence boundary:** the PR reports substantial automated/synthetic coverage but explicitly does not claim real microphone/cloud audio, macOS/Linux audio devices or end-to-end SSH testing. Those are author-reported limits, not results from running its code here.

Include this proposal in the maintainer/contributor comparison before PR-A/PR-C extraction. Coordinate the shared-session UX, capture/playback ownership and approach to conversational voice; do not assume one proposal replaces the other. It remains comparison material, not code to adopt or depend on without the previously agreed upstream commitment/merge criteria. This update changes the coordination shortlist, not the four candidate contribution groups. This planning note does not edit the public comment.

## Evidence from the existing implementation

### Inspection scope

Read-only static inventory of the checkout that supplied our test-app screenshots:

- Worktree: `item54-nested-menu-uat` (resolve its local location through Orca; no host-specific path is published here)
- Branch: `JLanders/item54-nested-menu-uat`
- Inspected HEAD: `655c44d50216c5c5bef675942e24c0d2bb3591fb`
- Comparison: `upstream/main...HEAD` at inspection time; **19 commits, 395 changed files, 44,365 insertions and 1,408 deletions**.
- The inventory classified 74 test files with 17,814 insertions. The remaining 321 files include product code, configuration and tooling—not 321 proven production-only changes. Mobile accounts for 24 changed files and 1,440 insertions.

These are the whole integration-branch figures, **not an estimate of PR-A's final size**. They demonstrate that the branch includes more than the proposed desktop-only submission. Ongoing work in other checkouts was not audited. This is not a new UAT run or a declaration that all ten slices, every platform or every acceptance criterion passed.

### Why not force four separate desktop Readback PRs?

The observed history is not four clean product-slice patches:

- `b4d94d20346` introduced response-scoped retained speech.
- `e6a6b5ef684` integrated retained recordings and paired clients across 310 files.
- `24350839163` added originating-Chat summary-model selection with changes across 68 files.
- Subsequent fixes cross shared behavior: admission boundaries, Off/cancellation, inherited defaults, summary selection, autoplay ownership hydration, failure retention and nested menu ownership.

Taking early commits or separating settings from their later fixes is not a demonstrated safe extraction. The existing validated behavior and its fixes should travel together unless a specific alternative boundary preserves them and materially improves review.

The static source inspection also shows shared feature code:

- Desktop result UI (`src/renderer/src/components/native-chat/media/NativeChatReadback.tsx` at the inspected local commit) presents attributed retained results and replay through one readback API/context.
- Voice settings (`src/renderer/src/components/settings/voice/VoiceReadbackSettings.tsx` at the inspected local commit) exposes Off/Read response/Read summary, summary-model choice and synthesis route in one settings group using shared preferences.
- Recording generation (`src/main/speech/readback-recording-generate.ts` at the inspected local commit) handles response and summary modes in one attributed recording, completion and storage path.
- Mobile result/client UI (`mobile/src/readback/MobileChatReadback.tsx` at the inspected local commit) is a distinct React Native consumer of shared recording identities/contracts, with its own player, RPC connection, AppState and client-selection lifecycle.

This supports a shared Readback contribution and a possible client/platform split. It does **not** prove that mobile/web code can be removed cleanly by excluding directories. Shared contracts and genuine consumers still need checking during extraction. The inspected implementation commit is local provenance; publishing this planning branch does not publish that implementation or make its source available as a GitHub permalink.

## Sources and interpretation

All ten local published ticket files below were read in full. They record combined-content approval at item 49 e628 and approval of the exact ten-slice breakdown/blockers at item 53 e643. Tickets 01/05 contain the later narrow first-activation amendment at item 54 e1073/e1074; preserve it rather than broadening historical backfill or unavailable-only acceptance.

Context: [combined specification](../spec.md), [lifetime-separation ADR](../decisions/lifetimes.md), and [our public coordination comment](https://github.com/stablyai/orca/issues/15817#issuecomment-8077784396).

The owner-reported UAT result is accepted as the existing baseline, not rerun here. Historical ticket `ready-for-agent`/`UNPERFORMED` labels are not treated as current implementation status. Conversely, visible UI, code presence and desktop UAT do not establish every bot/remote/browser/device outcome. The mapping leaves all original tickets, acceptance criteria and statuses unchanged.

## Complete ten-slice mapping

Letters identify proposed public contribution groups; the original slice numbers remain unchanged. Internal dependencies are fulfilled within a combined PR, not discarded.

| Slice | Approved title / source                                                                                                            | Approved blockers | Proposed upstream unit                    | Packaging decision                                                                                                                                                                                                                                             |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------- | ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 01    | [Save and replay Read response without Live](../slices/01-save-and-replay-read-response-without-live.md)                           | —                 | **PR-A — Desktop Readback**               | Keep the retained response/replay foundation with the already-integrated desktop behavior and its fixes.                                                                                                                                                       |
| 02    | [Hear an inexpensive spoken summary](../slices/02-hear-an-inexpensive-spoken-summary.md)                                           | 01                | **PR-A — Desktop Readback**               | Summary mode and configured model selection are already integrated; do not reconstruct an earlier incomplete product just to separate this ticket.                                                                                                             |
| 03    | [Keep personal inherited Readback choices](../slices/03-keep-personal-inherited-readback-choices.md)                               | 02                | **PR-A — Desktop Readback**               | Keep personal settings, hydration and inheritance with the actual behavior they govern and the UAT fixes.                                                                                                                                                      |
| 04    | [Autoplay only the eligible originating Chat](../slices/04-autoplay-only-the-eligible-originating-chat.md)                         | 01                | **PR-A — Desktop Readback**               | Keep automatic/manual playback ownership, Off, no-backlog and admission safety with the delivered desktop feature.                                                                                                                                             |
| 05    | [Retain attributable bot and remote readback](../slices/05-retain-attributable-bot-and-remote-readback.md)                         | 01                | **PR-A — Desktop Readback**               | Bot Chat is the same feature, not a later variant. Preserve normal routing/permissions and all attribution/remote acceptance. Remaining genuine host-transport work must be identified and completed or explicitly repackaged—not assumed done by desktop UAT. |
| 06    | [Use retained readback in paired browser and mobile Chat](../slices/06-use-retained-readback-in-paired-browser-and-mobile-chat.md) | 05                | **PR-B — Paired browser/mobile Readback** | Separate actual client playback/settings, media activation, codecs, device lifecycle and authorization. Existing code is not proof of completed physical-device acceptance.                                                                                    |
| 07    | [Prove legitimate Live access and separable lifetimes](../slices/07-prove-legitimate-live-access-and-separable-lifetimes.md)       | —                 | **E1 — Live evidence gate**               | Retain as an independent required prerequisite, not a scaffold/product PR. Include sanitized positive evidence or the actual blocker in the Live review process.                                                                                               |
| 08    | [Converse in desktop Chat with safe Live controls](../slices/08-converse-in-desktop-chat-with-safe-live-controls.md)               | 04, 07            | **PR-C — Desktop Live**                   | Ordinary and bot conversations receive the same Live capability. Complete capture controls, Stop/Pause/draft safety, ownership and work-lifetime separation land together.                                                                                     |
| 09    | [Converse with bots and remote agents through Live](../slices/09-converse-with-bots-and-remote-agents-through-live.md)             | 05, 08            | **PR-C — Desktop Live**                   | Cover normal bot configuration, host routing, permissions and late/interrupted output within the shared Live feature; no second bot voice engine or UI.                                                                                                        |
| 10    | [Converse safely in paired browser and mobile Chat](../slices/10-converse-safely-in-paired-browser-and-mobile-chat.md)             | 06, 08            | **PR-D — Paired browser/mobile Live**     | Separate actual browser/device capture, trusted signaling, permission/device/track lifecycle and physical interaction. Cover ordinary/bot and local/remote combinations.                                                                                       |

## Dependencies and landing order

The approved implementation DAG is unchanged:

```text
01 → 02 → 03
01 → 04
01 → 05 → 06
04 + 07 → 08
05 + 08 → 09
06 + 08 → 10
```

The grouped contribution DAG is:

```text
PR-A → PR-B
PR-A + E1 → PR-C
PR-B + PR-C → PR-D
```

- Five original dependencies become internal to their PR: 01→02, 02→03, 01→04, 01→05 and 08→09. Their acceptance ordering remains required within the combined contribution.
- The other six original dependency edges map to five distinct external edges because two independently require PR-A before PR-C. No requirement is dropped.
- E1 can proceed independently, under its own authorization; it does not block Readback.
- PR-B and PR-C can be reviewed independently after their own prerequisites. PR-C does not gain a dependency on paired Readback.
- A simple review order is **A, B, C, D**, with E1 complete before C. That is a preference, not an added implementation blocker.
- Browser/mobile support remains required for the completed feature; desktop landing first is a contribution sequence, not a silent reduction of scope.

## Acceptance evidence belongs to the contribution, not its ticket count

These are highlights, not replacements or reductions of the original acceptance criteria/scenario matrix. This planning task performs no model/media/device tests and passes no new implementation gates.

| Unit | Evidence to carry into review                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PR-A | Existing desktop UAT evidence and every applicable 01–05 acceptance result: real retained playable speech and summaries; actual selected/default model behavior, costs and failure semantics; synthesis/model licensing and packaging; private inheritance and hydration; selected-client/no-backlog autoplay, Off/manual arbitration and ordinary work cancellation; accurate response/turn/host attribution, normal bot permissions and queue behavior; narrow first-activation behavior; authorized access/deletion and late/partial outcomes. Do not call all platforms/remote cases passed merely because one desktop build was accepted. |
| PR-B | Complete slice 06 outcomes on actual supported browser/physical mobile clients: codecs, activation, permissions, touch/keyboard UX, personal settings, isolated selection/player ownership, safe audio access/deletion and reconnection. All desktop Readback modes and ordinary/bot/host contexts must work; no later bot version is planned.                                                                                                                                                                                                                                                                                                 |
| E1   | Positive normal-access entitlement/client identity and real delegation/media contracts; Pause input without losing output, Stop capture while admitted work/recordings continue, actual complete/partial/absent output and explicit restart. Denial/unavailable, source-only reasoning, credential transplant, paid fallback and hidden microphone recording do not satisfy the gate.                                                                                                                                                                                                                                                          |
| PR-C | E1 plus complete 08/09 behavior: genuine ongoing conversation through normal Chat; all Dictate/Live gestures and accessible controls; input-only Pause; original/latest draft safety; one client-wide mic and audible owner; continued coding after Stop; attribution, refusals/queueing, normal bots/remote hosts and retained late/interrupted output; no reconnect restart or unrelated automatic speech from Live-owned output. Do not split off safety to make an earlier partial Live PR.                                                                                                                                                |
| PR-D | Complete slice 10 evidence: client-owned browser/physical mobile capture, trusted media/signaling without long-lived credential transfer; secure context, permission deny/revoke and device/track loss; actual physical controls, Stop/Pause/draft safety, explicit restart, cross-client isolation and retained replay after autoplay denial. Verify the complete conversation/host/client combinations here.                                                                                                                                                                                                                                 |

Reuse existing justified behavior coverage and golden journeys according to repository policy; do not invent one test/framework per ticket. Native-focus checks belong on an isolated display/CI. A seeded screenshot is visual evidence, not proof of audible output, entitlement, cross-platform behavior or a physical device.

## Extraction work still required before opening PR-A

1. **Agree the foundation with maintainers.** The current public comment is coordination, not acceptance. Reuse merged upstream code; do not bet on unmerged proposals. If upstream selects another foundation, port the valuable behavior rather than insist on the original branch.
2. **Prepare a contribution branch, not the whole UAT branch.** The inspected diff already contains paired/mobile source and UAT tooling. Its 395-file size is a real review risk, even though it represents integrated feature work. Do not advertise that raw branch as a focused desktop PR.
3. **Separate by actual consumer/platform seams.** Native mobile players live under `mobile/packages/expo-two-way-audio/`; mobile UI/settings under `mobile/src/readback/` and `mobile/src/settings/`; paired web bindings include `src/renderer/src/web/preload-api/agents/web-readback-api.ts`. Shared APIs, RPC contracts, preferences, playback and server authority need consumer-level checking before deciding which contribution owns them. Directory filtering alone is not a demonstrated extraction.
4. **Preserve all relevant UAT fixes.** The commit history is not a ready-made ticket-per-commit series. Summary selection, menus, inherited defaults, recording/failure handling and autoplay hydration have later fixes that must remain with their consumers. Retain the working integration branch while extracting public patches.
5. **Identify incidental development changes.** `config/scripts/development/launch/run-uat.mjs`, its tests and the `655c44d5021` dev-profile recovery change require an explicit inclusion decision. Do not silently include unrelated launcher maintenance in a voice PR; propose it separately only if useful and agreed. Do not copy private tracker/spec/research artifacts into any product PR.
6. **Inventory remaining acceptance, not re-prove the owner's observation.** Record what the owner already accepted and which required platform, physical-device, bot/host or race checks remain. Code presence in the UAT checkout is not completion evidence for those other contexts. Finish required behavior or obtain an explicit scope decision before claiming a contribution complete.

If the actual cleanup/extraction or maintainer review demonstrates a better coherent split, revise these groups with that evidence. Do not return to one-PR-per-ticket solely because the original work plan had ten slices.

## Decisions intentionally not changed

- Original ticket contents, blockers, scopes, acceptance and status remain unchanged. PR grouping can combine implementation slices without rewriting them.
- Slice 08's generic P06/P07 proof wording does not establish that physical mobile Live was implemented in desktop UAT. The ticket's declared desktop scope and slice 10's physical-client requirements must be presented accurately; no mobile proof is waived.
- New GPT-Live-1.2 model/API/video availability is not proof of the required subscription/OAuth route or its video entitlement. Resolve route/contract changes explicitly through E1. Screen/video sharing and expanded computer interaction remain a separate future proposal, outside these ten slices.
- Each substantive upstream PR needs focused issue linkage under `.github/CONTRIBUTING.md`. Do not close the broad #15817 request from every partial PR; agree focused child issues where needed. Use #15817/#41691 as coordination context.
- Public branches target `stablyai/orca` from `SailorJoe6/orca` and the then-current `upstream/main`. No PR, commit, push or branch extraction is performed by this map update.

## Document validation

Validate all ten exact source titles/links and original blockers; all ten appear once in the mapping table. Verify four product groups plus E1 and preserve all eleven source dependency edges through internal ordering or the grouped DAG. Check local source/code links resolve. This verifies the map's completeness/consistency, not current product readiness or the clean extractability of the proposed patches.
