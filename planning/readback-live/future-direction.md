# Future voice, video and computer interaction

## Owner intention, separate from the current ten slices

Evolve the conversational capability toward an open-source, harness-independent voice-and-screen computer-use experience, using Orca's existing execution/computer-use capabilities. GPT-Live-1.2 is a candidate for the next conversational iteration. This is future direction, not evidence that Live/video is implemented or a request to expand the initial Readback PR.

[GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/) and its [Live guide](https://developers.openai.com/api/docs/guides/live) describe video input and client delegation to an existing agent/model/service. That supports the intended separation of conversation frontend and selected coding harness. It does not prove that the normal Codex subscription/OAuth route exposes video, or that API access is an acceptable silent substitute. Resolve that explicitly through authorized feasibility work.

[Skydive](https://openai.com/index/meet-skydive/) is a useful interaction reference, not a promise that changing the voice model reproduces its internal models, inference stack, action latency or safety behavior. Describe the desired capability rather than claiming parity.

## Design recommendations to review in the future proposal

These are retained recommendations from discussion, not additional owner-approved acceptance criteria for the current ten slices:

- Separate the conversational provider from the coding harness and from execution authority. Reuse normal Chat delivery, tool permissions and confirmations rather than a parallel agent framework.
- Explicitly distinguish the capture client, screen-sharing target, execution host and controlled computer. They need not be the same device.
- Keep stopping speech, microphone pause, screen-share pause, task cancellation, human takeover and session end understandable and independently controlled where required.
- Prioritize immediate stop/human takeover and existing approvals. Screen contents are untrusted observations, not permission to bypass user intent or tool authorization.
- Do not let retained synthesized reply audio imply retaining microphone recordings or screen video. Establish retention and disclosure deliberately.
- Measure a complete observe/delegate/act/observe interaction before promising low-latency product parity.

Develop a separate proposal and obtain scope/access decisions before implementation. This document does not authorize provider calls, capture, credentials, paid fallbacks or expanded computer control.
