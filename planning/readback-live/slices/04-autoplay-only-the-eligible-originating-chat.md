# 04: Autoplay only the eligible originating Chat

**What to build:** Best-effort autoplay a new ordinary recording only for its selected eligible originating Chat in the owning client; attach all other recordings silently for manual Play. Add automatic playback to the already-real retained path without requiring Live, changing audio ownership or starting capture.

**Blocked by:** 01 — Save and replay Read response without Live

**Status:** ready-for-agent

Approved content: item 49 e628; exact ten-ticket granularity/blockers and local publication: item 53 e643. Historical proposal wording is settled by those approvals. This ready-for-agent status is a planning label only: no implementation or runtime authorization. Future implementation requires separate authorization in a NEW upstream-based contribution/integration worktree; never edit this planning branch as product code or merge planning/prototype histories or local skills/domain artifacts.

**Scope:** Every currently available Readback mode, scope and client, at minimum desktop local ordinary Chat. Selected Chat means the actual owning window/floating pane and host-qualified conversation, not all visible splits or unread/presence activity. Prefer selection independently of OS app focus where straightforward; document any materially simpler stricter foreground-app trade-off and actual platform limits.

All acceptance below is UNPERFORMED. Every provider/model/media/device/capture/token or credential access/use/refresh requires separate explicit owner authorization and legitimately available routes; ticket approval is not call consent. No paid project API fallback, covert company-gateway routing, forged identity, credential transplant, fake files/results or silently dropped required client scope. Source/grammar/offline-prototype checks cannot replace actual provider/device proof.

## Acceptance criteria

- [ ] **S07, S08, S09, S63:** On receipt speak immediately only when the original Chat is selected/foreground-eligible; otherwise retain silently. Recheck queued eligibility at actual playback start and discard automatic speech intent if selection is lost. Returning, reopening, reconnecting or resuming never plays accumulated recordings; app switches/minimization/suspension have honest platform outcomes, not mobile-background guarantees.
- [ ] **S20:** Effective Off immediately suppresses current/queued scoped ordinary automatic speech and new ordinary admissions; admitted generation may finish silently and existing Play remains. Respect admission-time mode/route snapshots from every available scope, including 03 when it exists; re-enable never backfills.
- [ ] **S65:** Serialize simultaneous eligible automatic replies into one client-wide audible stream across windows. Manual Play or Live interruption stops competing sound without canceling Coding-agent work, changing reply owner or discarding actual recordings. Manual Play never changes Readback mode, calls a provider or opens a mic.
- [ ] **S69:** Autoplay denial/playback errors are distinct from a valid recording: retain playable bytes and explicit manual Play where allowed, never claim that rejected speech was heard or destroy the file. Ordinary eligibility is independent of Live; once 08 exists, Stop does not globally mute unrelated readback and late Live-owned audio stays silent.

## Named scenario outcomes

These are real observable acceptance cases on this ticket's stated scope, not source assertions or permission to run them now. Future-feature qualifications preserve the approved independent blockers; whichever ticket adds the missing behavior must verify it on all existing scopes.

- [ ] **M08 — Off while generation/playback is pending:** Effective Off stops new ordinary admissions and current/queued ordinary automatic speech in scope. An admitted recording may finish silently and saved Play remains unaffected. 08 verifies that Live-owned recording stays independent when Live is added.
- [ ] **M09 — Re-enable, project move, reopen, reconnect:** No historical mass regeneration, duplicate admission, wrong-project destination, or backlog autoplay; original response correlation remains.
- [ ] **M13 — Stop then readback eligibility:** A distinct ordinary reply follows enabled mode/selection eligibility independently of a mic session and never starts Live. Once 08 is present, explicitly Stop Live and prove late Live-owned output attaches silently with capture off while the distinct eligible ordinary reply may autoplay; 08 owns this added Live half if it lands later.
- [ ] **M19 — Autoplay denial versus valid recording:** Saved audio remains usable by manual Play where allowed; denial is not misreported as successful audible playback or lost recording.
- [ ] **M20 — Selected versus other chat; application background:** Immediate best-effort playback only under the chosen selected-client gate; returning does not replay the silent backlog; actual platform restriction is visible.
- [ ] **M21 — Simultaneous audible replies and manual Play:** No overlapping automatic/manual narrators; queued ordinary auto-speech rechecks eligibility and manual Play stops competing sound without changing recording ownership or canceling coding. Once 08 lands, Live interruption follows the same audible-owner rule and is verified there.
- [ ] **M39 — Client-wide windows, splits, floating panes:** Across client windows/splits/floating panes, only the selected owning Chat is automatic-speech eligible; surface moves cannot reroute playback/recording callbacks or enable capture. The one-Live-mic-destination half is implemented and verified by 08, not simulated here.

## Proof and verification gates

- [ ] **P08:** Check actual selected-chat eligibility across app switches/minimization on supported current clients, including browser/page suspension when those clients exist. Return/resume never plays backlog, manual playback never opens capture and real OS/browser limits are recorded. 08/10 separately verify explicit mic restart after loss; no mobile-background promise or unimplemented Live preclaim. Record the actual authorized result and limits; this gate is currently UNPERFORMED.
- [ ] Use selected-client playback and concurrency invariants with real retained recordings, then separately authorized real playback/activation checks and seeded rendered journeys. Neither fake audible success nor a document/DOM check proves sound or OS background support. Written Chat, real ingress, attributed response, retained replay or truthful failure are the acceptance seam; permanent tests protect costly silent invariants, while actual seeded surface/device checks prove usability.

**Tracking reference:** [Approved combined spec](../spec.md). Sxx story, Mxx named scenario and Pxx proof labels match the approved coverage; this file supplies the actionable outcomes without depending on past chat history.
