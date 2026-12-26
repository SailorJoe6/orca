# 03: Keep personal inherited Readback choices

**What to build:** Let users choose one personal global Readback mode, override it personally for a project or durable Chat conversation, and see the effective value/inheritance while real response and summary recordings obey those choices. Default removes an override; explicit modes stay pinned.

**Blocked by:** 02 — Hear an inexpensive spoken summary

**Status:** ready-for-agent

Approved content: item 49 e628; exact ten-ticket granularity/blockers and local publication: item 53 e643. Historical proposal wording is settled by those approvals. This ready-for-agent status is a planning label only: no implementation or runtime authorization. Future implementation requires separate authorization in a NEW upstream-based contribution/integration worktree; never edit this planning branch as product code or merge planning/prototype histories or local skills/domain artifacts.

**Scope:** Conversation > personal project > personal global, with projectless/folder Chat fallback. Use stable project/conversation and execution-host identity, never transient tab/provider-child/process identity. Cover every currently supported ingress/client; 05/06 extend the same existing personal ownership/storage contract rather than inventing broader sync.

All acceptance below is UNPERFORMED. Every provider/model/media/device/capture/token or credential access/use/refresh requires separate explicit owner authorization and legitimately available routes; ticket approval is not call consent. No paid project API fallback, covert company-gateway routing, forged identity, credential transplant, fake files/results or silently dropped required client scope. Source/grammar/offline-prototype checks cannot replace actual provider/device proof.

## Acceptance criteria

- [ ] **S11, S12, S13, S14:** Expose the single Off / Read response / Read summary mode at personal global scope and Default/inherit at personal project and conversation scopes. Show effective mode and provenance; most-specific explicit value wins in actual admitted response/summary recordings.
- [ ] **S15, S16:** Save the durable conversation override through tab close/reopen and Coding-agent process restart. A genuinely new conversation or same-id-looking conversation on another execution host never inherits it accidentally.
- [ ] **S17:** Default means absence of an override and resumes inheritance after parent changes. Explicit Off / Read response / Read summary stays pinned even when equal to today's parent, and is not deleted as redundant.
- [ ] **S18, S19:** Projectless and folder workspaces use personal global mode unless a durable conversation override exists. Preferences remain personal through existing storage/sync ownership: no team/repo mutation, coding model change, teammate policy, new cross-device synchronization or transfer of another client's capture/autoplay state. Hydrate relevant saved overrides before admitting work, never briefly use a global fallback that speaks unexpectedly.
- [ ] **S20:** Resolve effective mode and project association at new response admission, not request send or pane render; capture mode/routes/owner/response consistently. Later changes preserve admitted artifacts. Off stops new scoped ordinary admissions and existing/queued ordinary automatic speech while admitted recording may finish silently; Live-owned output and saved Play remain unaffected. Re-enable/project move/reopen/reconnect does not regenerate history, duplicate a job, relabel audio or move its destination. If 04/08 are not yet present, their automatic/Live interaction is verified when added, not represented as implemented here.

## Named scenario outcomes

These are real observable acceptance cases on this ticket's stated scope, not source assertions or permission to run them now. Future-feature qualifications preserve the approved independent blockers; whichever ticket adds the missing behavior must verify it on all existing scopes.

- [ ] **M03 — Off and proposed initial default:** Unconfigured mode remains Off; explicit override resolution cannot disable STT or existing saved Play. Once 08 exists, ordinary Off does not suppress Live-owned recording; 08 exercises that independent output owner rather than this ticket claiming Live now.
- [ ] **M04 — Global/project/conversation precedence:** Each most-specific explicit mode wins; Default inherits; explicit equal-to-parent values remain pinned when parents change; projectless chats fall back appropriately.
- [ ] **M05 — Durable conversation override:** Close/reopen and coding-process restart preserve the conversation choice; a new conversation or same-id-looking chat on another host does not inherit accidentally.
- [ ] **M06 — Persistence hydration and settings privacy:** No transient global fallback starts unwanted audio before the conversation override loads; preferences remain personal and do not mutate team/repo or another client's mic state.
- [ ] **M07 — Scope/mode change while work runs:** Before response admission the latest effective mode applies; after admission the job retains its captured mode/route and does not duplicate or relabel audio.
- [ ] **M08 — Off while generation/playback is pending:** Effective Off prevents new ordinary admissions in scope; an admitted job may finish its original recording silently and saved Play remains available. If 04 exists, current/queued scoped ordinary automatic speech stops; if 08 exists, Live-owned recording remains unaffected. Those extensions must verify these interactions when they land, not block durable preferences now.
- [ ] **M09 — Re-enable, project move, reopen, reconnect:** No historical mass regeneration, duplicate admission, wrong-project destination, or backlog autoplay; original response correlation remains.

## Proof and verification gates

- [ ] **P09:** Verify actual personal override persistence/ownership through real reopen/restart, host-qualified identity and paired clients where already available. Exercise recording authorization/deletion races and no log/transcript-link disclosure on this preference-controlled path; cross-window audible/mic arbitration remains unchanged and is checked with 04/08 when present. If paired scope lands later, 06 verifies this personal hierarchy there. Record the actual authorized result and limits; this gate is currently UNPERFORMED.
- [ ] Use sparse-inheritance/provenance prior art but not its unrelated product hierarchy. Add costly persistence/hydration/explicit-pin and admission-race invariants, plus real reopen/restart and personal-ownership proof on available paired clients. Written Chat, real ingress, attributed response, retained replay or truthful failure are the acceptance seam; permanent tests protect costly silent invariants, while actual seeded surface/device checks prove usability.

**Tracking reference:** [Approved combined spec](../spec.md). Sxx story, Mxx named scenario and Pxx proof labels match the approved coverage; this file supplies the actionable outcomes without depending on past chat history.
