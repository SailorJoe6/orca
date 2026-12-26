# Orca

Shared language for Orca's domain.

## Language

### Conversational voice

**Conversational voice**:
Orca Chat's harness-independent voice interaction, encompassing speech-to-text input, **Enhanced readback**, and **Live mode**.

**Enhanced readback**:
Spoken output from a **Coding agent** response, optionally prepared by **Enhanced rewrite**, with a **Recorded response** for replay.
It does not require **Live mode** or a realtime **Voice model**.

**Enhanced rewrite**:
The inexpensive-model spoken summary of a **Coding agent** response used by the Read summary **Readback mode**, leaving the written answer unchanged.
_Avoid_: Input dictation cleanup

**Readback mode**:
The choice of Off, Read response without summarization, or Read summary with **Enhanced rewrite** for ordinary **Enhanced readback**.
A conversation's saved choice can inherit from its project and personal default.

**Reply audio owner**:
The single producer of a reply's spoken output and **Recorded response**, either **Live mode** or **Enhanced readback**.
Ownership belongs to the reply rather than the whole application or microphone session.

**Voice model**:
The separate realtime conversational model for **Live mode**, handling listening and speaking while delegating most substantive work to the **Coding agent** through **Chat delivery**.

**Coding agent**:
The existing agent carrying out substantive work, including coding and research, independently of how speech input or output is provided.

**Chat delivery**:
The ordinary Orca Chat mechanism through which typed or spoken requests reach the **Coding agent**.
It includes steering where the harness supports it, not a guarantee of steering across every harness.

**Dictate mode**:
Orca's microphone-to-text input mode, placing a transcript in the composer for editing or submitting it according to how dictation ends, distinct from **Live mode**.

**Live mode**:
The explicitly user-started, chat-bound state for open voice conversation, where completed utterances are submitted automatically without ending the conversation and spoken replies can be interrupted while coding or research continues.
It ends through the UI stop control, when the user focuses another UI tab, or on loss of the voice connection.

**Live input pause**:
The microphone-input mute within **Live mode**, leaving the conversation, its target, submitted coding work, and incoming replies active until input is resumed or **Live mode** ends.

**Recorded response**:
The retained replayable audio linked to its corresponding chat response, whether produced by **Enhanced readback** or a **Voice model**.
Recording availability after interruption depends on the actual speech tools.

**Manual playback**:
User-initiated listening to a saved **Recorded response**, independent of **Live mode** and never enabling it in this release.
