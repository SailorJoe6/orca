# Separate live voice from response lifetimes

Orca-owned enhanced readback prepares an unsummarized speakable response or an inexpensive spoken summary from normal coding-agent output, retaining synthesized audio linked to the unchanged written response.
Readback and foreground-eligible autoplay do not depend on Live or a realtime voice model; existing speech-to-text remains the input path, and playback is independent of microphone capture.
Live remains a separate realtime conversational frontend, with one audio owner per handled reply so that Live-owned replies do not also incur ordinary readback while unrelated replies still follow readback settings.

## Consequences

Live's prior provider direction is legitimate Codex OAuth/subscription-backed access without an OMP terminal; readback synthesis and inexpensive rewriting need their own authorized capability decisions, not an assumed shared Live provider or pipeline.
Paid project-API access remains excluded, and OMP source/configuration findings establish neither personal ownership, historical routing, portable entitlement, nor permission to use a company gateway.

Complete recordings after speech interruption are optional and depend on the available tools; no transport's ability to provide a complete or partial recording is assumed.
If interruption cuts off the response stream, do not force completion, reconstruct missing speech, or introduce a second synthesis solely to fill the interrupted recording.

Live input pause mutes only microphone input, preserving Live, its original target, available unfinished text, submitted coding work, and incoming replies; Resume is not a new conversation or a submission.
Pause neither performs Stop draft recovery nor manufactures an utterance-end event; already-sent audio and late provider turns require integration proof.

Enhanced readback records the response and autoplays on receipt when the tab is foreground-eligible; otherwise it remains silently available for manual replay, without enabling Live.
Prefer the selected-chat eligibility rule independently of OS application focus where straightforward and platform-supported, permitting stricter foreground-application gating if materially simpler; automatic-playback eligibility never defines microphone capture or Live lifetime.

Reply recordings use their chat's access and deletion rules, with no separate microphone archive.
This policy makes no guarantee about provider-side retention.

Loss of the voice connection stops capture and requires an explicit restart of live mode, while coding work continues.
This does not promise transparent audio recovery.

One personal Readback mode replaces separate readback/rewrite/typed-only recording toggles: Off, Read response, or Read summary, with project and durable Chat-conversation overrides taking precedence and Default inheriting.
The conversation override survives reopening and coding-process restart; an unconfigured Off default is proposed for owner review, not an additional explicit owner answer.

Stopping Live or leaving its tab must not cancel submitted coding work, abandon already-owned reply recordings, or reroute pending responses; manual playback never enables Live.
Per-reply ownership survives Stop, while ordinary readback remains available for replies not handled by Live instead of globally suspending unrelated audio generation.

The first release covers coding-agent Chat tabs and bot tabs on desktop, browser, and mobile clients; group chats are deferred.
Remote agent support and normal bot routing and provenance are preserved.

Each Orca client permits one live voice conversation across all its windows, with one microphone destination; this is not server-wide exclusion, cross-device microphone takeover, or mirrored autoplay on other clients.
Leaving a tab must not silently start capture for another chat.

Preserve Dictate mode's existing end and submission behavior; only Live automatically submits completed utterances when speech ends and stays live afterward.

Explicit Live Stop returns to idle Dictate with microphone capture off; it is not an utterance-end submission and never restarts the microphone or automatically submits a partial instruction.
For an unfinished utterance, append available unsent text to the original composer's latest draft only when straightforward with existing tools, otherwise discard it without forcing recovery; Live uses established provider turn events where available, with exact event semantics still requiring proof.
