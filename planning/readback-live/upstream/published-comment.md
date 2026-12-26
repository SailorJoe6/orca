# Published coordination comment

Source: https://github.com/stablyai/orca/issues/15817#issuecomment-8077784396 — posted as **SailorJoe6**. The text below is the owner-edited posting copy; screenshot references are mirrored locally for portable rendering. Subsequent GitHub edits, if any, must be reconciled explicitly rather than assumed to match this snapshot.

---

I’m working on core reply read-aloud and replay support for Orca. I also plan to add a **separate Live conversational voice capability**, followed by optional video/screen sharing and computer-use integration in a later iteration.

When readback is enabled, new agent replies are read aloud while their chat is in the foreground. For background chats, audio is generated and attached silently. Generated recordings remain attached to their replies for replay, including spoken summaries of content that is awkward to read aloud, such as code blocks, tables, and image descriptions or references in the written reply.

Speech can be synthesized locally. Summarization can use a cloud model or a local model, such as one served through Ollama. The summary model can be selected independently and defaults to the originating chat’s configured model. This complements Orca’s existing dictation with spoken replies, without requiring a Live session.

### Current readback UX — work in progress

These screenshots show the current test app with sample conversation content. They illustrate the implemented readback UI and settings, not Live voice or the later audiovisual capabilities. The design is still open to alignment with Orca’s preferred direction.

![Current reply readback UI, with retained recordings and replay controls](assets/readback-conversation.png)

_Reply-level readback status and replay controls, with the chat’s inherited readback policy visible above the conversation._

![Current readback settings](assets/readback-settings.png)

_Current readback configuration in the test app._

I’m aware of the overlapping work in #78794 and #79274, and the native Codex Live work around #41705 and #78860. Before opening another PR, I’d like to coordinate with maintainers and contributors rather than introduce unnecessary duplication.

My current approach is to keep the work independently mergeable against `main`, without dependencies on pending PRs. If maintainers have selected a foundation, I’m happy to adapt to that direction or contribute missing pieces rather than insist on landing my implementation unchanged. Any implementation reuse would preserve the original authorship and attribution.

A few questions would help:

1. **Has a readback or Live implementation been selected as the intended upstream foundation?** If so, could you point me to that decision?
2. **Would separate, focused contributions for reply readback/replay and Live voice fit the preferred architecture?** I’m aiming to reuse Orca’s existing chat, permissions, and runtime boundaries rather than introduce a parallel agent system.
3. **Is this the right tracking issue for readback, with Live coordination under #41691, or would narrower issues be preferable?**

For a **separate follow-up**, I plan to investigate [GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/) for full-duplex conversation, followed by optional live video/screen sharing connected to Orca’s existing computer-use capabilities, with execution handled by the selected coding harness. The goal is a harness-independent conversational computer-use experience. This would not expand the scope of the initial readback contribution.

I can follow up with a short demonstration, precise implementation scope and limitations, and proposed PR boundaries once those are ready.
