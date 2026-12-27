# Bead: sase-25a.1.5 — Reply boxes and copy buttons that stay on the right machine

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.5` · **Size:** medium
**Created:** 2026-12-26 20:51:56 EST · **Closed:** 2026-12-27 10:59:26 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

replies: open a reply box for feedback and custom answers, and start copied prompts with the machine's tag.

## Notes

[2026-12-27T15:07:53Z · sase-25a.1.5] PROPOSED FOLLOW-UP: sase-telegram tests share fixed /tmp paths between checkouts — tests/test_inbound.py, test_integration.py, test_outbound.py, test_pending_actions.py and test_rate_limit.py use names such as /tmp/test_awaiting_feedback.json, so two agents testing the plugin at the same time on one machine write the same files. Use tmp_path instead. Found by reading while two workspaces were running the suite; no failure was seen.

[2026-12-27T15:08:02Z · sase-25a.1.5] PROPOSED FOLLOW-UP: a photo sent into a Telegram reply box launches an agent — images.py never looks at the message being replied to, so a photo with a caption sent as feedback starts a new agent instead of answering the prompt. It did this before the group too, but a reply box makes it likelier. Found by reading; not reproduced.

[2026-12-27T15:59:26Z · sase-25a.1.5] Verified in sase-telegram with `sase tool run check`: ruff, mypy and 1176 tests pass, 37 of them new in tests/test_group_replies.py. Seven deliberate breaks of the new code each made those tests fail. Telegram was faked throughout; no reply box has been opened on a real phone yet, so check one in the switch phase.

What it does: in a group, Feedback and custom answers open a ForceReply box under the card. A reply to the box or the card answers, and finishing one clears both. Gate input prompts keep their buttons and add 'Reply to this message', except choices, which only buttons can answer. Every machine except the default puts '@<machine> ' in front of copied prompts, and the tag counts toward the 256 characters.

Differences from the plan: (1) The two Fork buttons in /show (clan and session) are tagged too. The plan says to leave /show references alone, but those buttons copy '#fork:' prompts, which would run on athena. (2) A stored Retry or Redo prompt is tagged when it is sent, not when stored, so buttons from before the switch are covered.

Additions: a Feedback, custom-answer or input tap on an old private-chat card asks in the group, as phase inbound's note asks. A late reply to a finished prompt says it was already handled instead of launching an agent. If the box can't be sent, the card keeps its buttons.

For phase inbound: both phases edit text_messages.py. One waiting answer now has two entries in awaiting_feedback.json (card and box), so the single-entry fallback for unreplied text no longer matches in a group.

## Dependencies

- **Depends on:** [sase-25a.1.1](sase-25a.1.1.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-25a.1.3](sase-25a.1.3.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-25a.1.6](sase-25a.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.5/README.md) | [sase-25a.1.5](sase-25a.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-telegram | [`sase-telegram@6acc493`](https://github.com/sase-org/sase-telegram/commit/6acc4931aac50b0120c916b60f62167160ab2fe1) | feat(telegram): keep typed answers and copied prompts on the right machine | [sase-25a.1.5](sase-25a.1.5.md) | 2026-12-27 11:00:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25a.1.4][1] | Replies phase landed; check its notes for integration with inbound | 2 |
| read-by | [agent:sase-25a.1.5][2] | Need the phase scope and design file | 3 |
| read-by | [agent:sase-25a.1.6][3] | Dependency notes for phase late | 1 |
| read-by | [agent:sase-25a.1.7][4] | Check earlier/later phase notes for phase switch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md

<!-- sase:referenced-by:end -->
