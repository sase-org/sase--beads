# Bead: sase-259.1.5 — Copy buttons on Telegram gates

[Bead Pages](../README.md) / [sase-259.1](sase-259.1.md) / sase-259.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-259.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-259.plan.md) · **Assignee:** `sase-259.1.5` · **Size:** medium
**Created:** 2026-12-26 18:09:55 EST · **Closed:** 2026-12-27 02:47:03 EST
**Plan:** [202612/gate\_copy\_panel.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_copy_panel.md)

## Description

telegram: Show declared snippets as copy buttons under the decisions and render backtick text in gate notes as tappable code.

## Notes

[2026-12-27T07:46:43Z · sase-259.1.5] PROPOSED FOLLOW-UP: Refreshing a stale Telegram plan review sends MarkdownV2 text as plain text — in sase-telegram, _edit_refreshed_review (inbound_handlers/gate_callbacks.py) passes the text from format_notification to edit_message_text without parse_mode="MarkdownV2", so the refreshed card would show backslashes and asterisks. Found by reading the code, not reproduced live; it predates this phase.

[2026-12-27T07:46:54Z · sase-259.1.5] PROPOSED FOLLOW-UP: Say in the "Copy items in custom gates" section of docs/reference/automation/notification-gates.md that Telegram shows declared snippets as copy buttons — left out here because the page is at its word cap (see the split proposed on sase-259.1.4). The behavior is documented in sase-telegram docs/outbound.md under "Copying from a gate".

[2026-12-27T07:47:03Z · sase-259.1.5] Work is in the linked sase-telegram repo. Declared snippets show as copy buttons below the decisions and survive redraws; an open plan choice hides them. Values over 256 characters print whole as code blocks, or are counted as only in the TUI when the message is full. Backtick text and closed fences in the notes of every non-question gate render as code, with Patch names untouched inside it; unmatched backticks stay plain. Generic gate messages now always fit one 4096-character message, including long notes and the preview. An older sase without the wrapper shows no copy buttons. sase tool run check passed in sase-telegram (run e4055b0181a9fed4dd8c44a21bed4a31, 1139 tests). Tests cover the 256/257 edge, backticks and backslashes, long quoted notes, redraw after a toggle, older sase, and unchanged decision callbacks. Not tried against live Telegram.

## Dependencies

- **Depends on:** [sase-259.1.4](sase-259.1.4.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-259.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.5/README.md) | [sase-259.1.5](sase-259.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-telegram | [`sase-telegram@fa410e9`](https://github.com/sase-org/sase-telegram/commit/fa410e9ffc0d04a986d4f36446e4238ac0a2a9ef) | feat(gate): show copy buttons and tappable code on Telegram gates | [sase-259.1.5](sase-259.1.5.md) | 2026-12-27 02:48:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-259.1.5][1] | Confirm the close | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.5/README.md

<!-- sase:referenced-by:end -->
