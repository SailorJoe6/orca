# Approved implementation slices

These ten files preserve the published planning contracts and original approval/proof metadata. Their historical readiness/authorization headers are not current Orca/Pocock status and do not override the later planning-workflow agreement.

| Slice | Requirement contract                                                                                    | Approved blockers |
| ----- | ------------------------------------------------------------------------------------------------------- | ----------------- |
| 01    | [Recorded Read response](01-save-and-replay-read-response-without-live.md)                              | —                 |
| 02    | [Spoken summary](02-hear-an-inexpensive-spoken-summary.md)                                              | 01                |
| 03    | [Personal inheritance](03-keep-personal-inherited-readback-choices.md)                                  | 02                |
| 04    | [Eligible autoplay](04-autoplay-only-the-eligible-originating-chat.md)                                  | 01                |
| 05    | [Bot/remote attribution and retained Readback](05-retain-attributable-bot-and-remote-readback.md)       | 01                |
| 06    | [Paired Readback](06-use-retained-readback-in-paired-browser-and-mobile-chat.md)                        | 05                |
| 07    | [Legitimate Live access and lifetime proof](07-prove-legitimate-live-access-and-separable-lifetimes.md) | —                 |
| 08    | [Safe desktop Live](08-converse-in-desktop-chat-with-safe-live-controls.md)                             | 04, 07            |
| 09    | [Bot/remote Live coverage](09-converse-with-bots-and-remote-agents-through-live.md)                     | 05, 08            |
| 10    | [Paired Live](10-converse-safely-in-paired-browser-and-mobile-chat.md)                                  | 06, 08            |

The [current contribution map](../contributions/pr-map.md) groups these into four candidate product PRs plus 07's evidence gate. A combined PR must fulfill internal dependencies; grouping does not waive them. Bot Chat is the same normal conversation pipeline, not a second voice implementation. Paired client behavior can be a separate contribution.

Any original `.scratch`, `/tmp`, tracker or local worktree path in a source file is a provenance pointer, not a required fallback to noncanonical documents. Use this committed directory for contracts and Orca/Pocock for current execution status.
