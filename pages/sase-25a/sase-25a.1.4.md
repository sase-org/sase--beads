# Bead: sase-25a.1.4 — Route every incoming update to exactly one machine

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.4` · **Size:** medium
**Created:** 2026-12-26 20:51:56 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

inbound: apply the rules to text, commands, photos, albums and button taps, check chat and sender separately, and react with eyes when a machine takes a message.

## Notes

[2026-12-27T15:11:30Z · sase-25a.1.4] PROPOSED FOLLOW-UP: Code markers land in the wrong place after an emoji — sase-telegram inbound.reconstruct_code_markers slices Python strings with Telegram entity offsets, but Telegram counts UTF-16 units, so every emoji before a code span shifts the backticks by one. Checked: "🎉 run foo now" with foo as code becomes "🎉 run f`oo `now". Affects prompts, captions and feedback in private chats and the group. The bug was there before this phase; not fixed here.

[2026-12-27T15:11:40Z · sase-25a.1.4] For sase-25a.1.5 (replies): after the move to the group, a Feedback tap on an old private-chat card still opens a prompt, but text sent in the private chat only gets the pointer to the group, so it cannot answer that prompt. Send the ForceReply prompt to the group (credentials.get_chat_id()), not to the chat of the tapped card. In a group only a reply answers a prompt: _handle_text_message looks it up by the ID of the replied-to message in awaiting_feedback.json, so the ForceReply prompt needs its own key there. _answers_prompt() in text_messages.py uses the same lookup to keep a leading tag in feedback.

## Dependencies

- **Depends on:** [sase-25a.1.1](sase-25a.1.1.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-25a.1.3](sase-25a.1.3.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-25a.1.6](sase-25a.1.6.md) ◐ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.4/README.md) | [sase-25a.1.4](sase-25a.1.4.md) | 0 |
