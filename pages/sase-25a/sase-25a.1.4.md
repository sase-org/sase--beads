# Bead: sase-25a.1.4 — Route every incoming update to exactly one machine

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.4` · **Size:** medium
**Created:** 2026-12-26 20:51:56 EST · **Closed:** 2026-12-27 11:19:12 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

inbound: apply the rules to text, commands, photos, albums and button taps, check chat and sender separately, and react with eyes when a machine takes a message.

## Notes

[2026-12-27T15:11:30Z · sase-25a.1.4] PROPOSED FOLLOW-UP: Code markers land in the wrong place after an emoji — sase-telegram inbound.reconstruct_code_markers slices Python strings with Telegram entity offsets, but Telegram counts UTF-16 units, so every emoji before a code span shifts the backticks by one. Checked: "🎉 run foo now" with foo as code becomes "🎉 run f`oo `now". Affects prompts, captions and feedback in private chats and the group. The bug was there before this phase; not fixed here.

[2026-12-27T15:11:40Z · sase-25a.1.4] For sase-25a.1.5 (replies): after the move to the group, a Feedback tap on an old private-chat card still opens a prompt, but text sent in the private chat only gets the pointer to the group, so it cannot answer that prompt. Send the ForceReply prompt to the group (credentials.get_chat_id()), not to the chat of the tapped card. In a group only a reply answers a prompt: _handle_text_message looks it up by the ID of the replied-to message in awaiting_feedback.json, so the ForceReply prompt needs its own key there. _answers_prompt() in text_messages.py uses the same lookup to keep a leading tag in feedback.

[2026-12-27T16:19:12Z · sase-25a.1.4] Verified in sase-telegram, merged onto 6acc493 (sase-25a.1.5): `sase tool run check` run afe57721fa282a1631e97431d8956fac passes (ruff, mypy, 1261 tests). tests/test_group_inbound.py sends real telegram.Update objects, shaped like the ones recorded in sase-25a.1.1 note 4, through the dispatcher as athena, apollo and mac, and counts launches, replies and reactions. Breaking each of 15 rules on purpose made a test fail each time. Not tried against live Telegram: no group is configured yet, so the 👀 and the group answers are first seen in the switch phase.

For sase-25a.1.6 (late): dispatch._dispatch_message decides per message and images._claim_media_group per finished album; both put the decision before _show_seen, which is the place to hold back a late launch. inbound_handlers/group_messages.py has the facts, the one-line answers and the reaction.

Choices the plan left open: a reply that answers no prompt loses a tag naming its own machine, so "@apollo /list" on an apollo card is a command; a command naming another bot that arrives by reply or tag is refused with one line; "@all /list" as a photo caption is refused, because a caption is not a command; messages that run nothing get an answer but no 👀. Note 2 is settled: sase-25a.1.5 already sends the reply box to the group.

## Dependencies

- **Depends on:** [sase-25a.1.1](sase-25a.1.1.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-25a.1.3](sase-25a.1.3.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-25a.1.6](sase-25a.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.4/README.md) | [sase-25a.1.4](sase-25a.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-telegram | [`sase-telegram@477b0d0`](https://github.com/sase-org/sase-telegram/commit/477b0d0a8839328fcb922395a82a13294b2b93bb) | feat(telegram): route every group message to exactly one machine | [sase-25a.1.4](sase-25a.1.4.md) | 2026-12-27 11:20:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25a.1.4][1] | Check for changes before closing | 2 |
| read-by | [agent:sase-25a.1.5][2] | See whether inbound landed and what it expects from replies | 2 |
| read-by | [agent:sase-25a.1.6][3] | Dependency notes for phase late | 1 |
| read-by | [agent:sase-25a.1.7][4] | Check earlier/later phase notes for phase switch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md

<!-- sase:referenced-by:end -->
