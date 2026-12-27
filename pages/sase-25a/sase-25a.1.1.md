# Bead: sase-25a.1.1 — Create apollo's bot and the group, test replies, start the apollo pilot

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.1` · **Size:** medium
**Created:** 2026-12-26 20:51:54 EST · **Closed:** 2026-12-27 09:55:31 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

setup: walk Bryan through the bot and group, run the go/no-go reply test, then turn on apollo in its own private chat by configuration alone.

## Notes

[2026-12-27T02:12:53Z · sase-25a.1.1] SETUP PROGRESS (turn 1, nothing live changed): asked Bryan for the bot, group and token. Facts checked: (a) the live bot on athena is @sase_athena2_bot; apollo's old ~/.sase/telegram_bot_token (Sep 3) belongs to the unused @sase_athena_bot, so it cannot clash with athena, but it must still be moved aside. (b) athena has no ~/.sase/telegram_bot_token; its token comes from pass (telegram_sase_bot_token). (c) apollo has no telegram_is_enabled flag and telegram_receiver is disabled. (d) Bob colours are athena blue, apollo orange, mac green; the three 640x640 JPGs are registered as explicit image artifacts of this agent. (e) apollo had 15.7 GiB free, under its 20 GiB clone floor, so sase repo open chezmoi and sase-telegram are refused in workspace clones until builds drain; sase disk reap would free under 200 MB. Remaining: steps 2 to 4 of the plan phase.

[2026-12-27T02:38:37Z · sase-25a.1.1--1] SETUP PROGRESS (turn 2): step 2 mostly checked. Apollo bot is @sase_apollo_bot (id 9093731889), athena bot @sase_athena2_bot (id 8629637941) is renamed Athena; both report can_read_all_group_messages=true. Owner id 8990449281. The Apollo bot had an empty update queue although athena refused five group messages (athena update ids 141919326 to 141919332), so the group id and type are still to be read. Chezmoi config for the pilot is written (shared notification rules and telegram routine in sase.yml, per-machine env plus enabled in sase_athena.yml and sase_apollo.yml); config show before and after on athena differs only by the remote-attention rule, the routine description and an explicit enabled: true. Without ~/.sase/telegram_is_enabled both apollo entry points exit at once. Next: gate that runs the reply test (records in ~/.sase/telegram/reply_test/ on apollo) and then starts the pilot only if it passed.

[2026-12-27T03:29:05Z · sase-25a.1.1--2] SETUP PROGRESS (turn 3): the first reply test ended incomplete and the pilot step changed nothing. Cause: Bryan's four 'hi' messages (03:06 UTC, Apollo update ids 4089946 to 4089949) arrived in the Apollo bot's private chat; neither bot got any group message after 21:25 EST, so the group id and type are still unread and Apollo's membership is unproven. Correction to turn 2: config commit 09b291ca is on chezmoi origin but is not installed on apollo or athena yet; the pilot step installs it with chezmoi update on both (no local drift on either). The new gate runs a guided test: the Apollo bot prompts Bryan, points out messages sent to the wrong chat, asks for wrong group settings to be fixed, proves that athena's bot reads plain group messages, then checks the reply and the tap. Simulated in 15 scenarios. Records again in ~/.sase/telegram/reply_test/ on apollo; the pilot still starts only on a pass.

[2026-12-27T14:08:09Z · sase-25a.1.1--3] REPLY TEST PASSED and PILOT STARTED (turn 4). Facts for phase inbound, read by @sase_apollo_bot on 2026-12-27 14:03 to 14:05 UTC (full records on apollo: ~/.sase/telegram/reply_test/updates.json and result.json):
- Group: chat id -1005628588311, type supergroup, title SASE, topics off (no is_forum key on chat). Bryan's user id 8990449281. Bot ids: Apollo 9093731889, Athena 8629637941 (@sase_athena2_bot).
- Both bots read plain group messages (athena_reads_group true; athena's receiver logged them as updates 141919334 to 141919339 and rejected each as an unauthorized chat).
- Plain message keys: message_id, from, chat, date, text. A command adds entities (type bot_command, '/start@sase_apollo_bot sase', offset 0 length 22). from has id, is_bot, first_name, last_name, language_code (no username).
- Reply to athena's bot, as seen by APOLLO's bot: the original is NOT hidden. Keys message_id, from, chat, date, text, message_thread_id (3, equal to the replied-to message id, although topics are off) and reply_to_message with message_id 3, from {id 8629637941, is_bot true, first_name Athena, username sase_athena2_bot}, chat, date, text, reply_markup. There is no is_topic_message key. So reply_to_message.from.id is enough to route here; the hidden-original rule (thread id without reply_to_message) stays a safeguard and was not observed.
- The button tap on athena's message did not reach apollo's bot (tap_reached_apollo false); athena received it.
- Pilot: chezmoi 09505b42 applied on both machines, token moved into place (old token and cursor kept as *.old-20261227), both schedulers and receivers restarted and running. Apollo's cursor starts at 2026-12-27T14:05:27Z and no old notice was sent. Athena sent its own notices at 14:05 and 14:06 UTC as before.
Remaining: Bryan answers one real apollo gate from the Apollo bot's private chat and launches one agent there.

[2026-12-27T14:24:06Z · sase-25a.1.1--4] SETUP PROGRESS (turn 5): Bryan answered a real apollo gate from the Apollo chat: custom-876514f1 has source telegram in response.json and decision_receipt.json, and apollo receiver update 4089954 is the tap. Still missing: the agent launch from that chat. The receiver got no text message up to 14:23 UTC, its queue was empty (pending_update_count 0), and it was running and connected, so the launch text was never sent; nothing failed. Athena checked at 14:17 UTC: receiver and scheduler running, own notices sent at 14:13 UTC as before. Remaining: one launch from the Apollo chat, then epic-symbols and close.

[2026-12-27T14:55:22Z · sase-25a.1.1--5] PROPOSED FOLLOW-UP: Telegram launch message loses its agent name and buttons when the agent is slow to claim a name — sase-telegram inbound_handlers/agent_launch.py polls agent_meta.json for 8 seconds (_resolve_launch_result_agent_name). In the apollo pilot, launch 20261227094927 spawned at about 14:49:31 UTC and its runner started at 14:50:50, so the poll timed out. _send_launch_notification then sends no name line, no action keyboard and no kill pending action, so Bryan cannot stop that agent from the message. The poll also runs inside the update handler. Possible fix: send the message at once and edit in the name and buttons when the name is claimed. No existing bead found for this.

[2026-12-27T14:55:31Z · sase-25a.1.1--5] Verified on 2026-12-27. (1) Reply test passed: the group is a supergroup with topics off, a reply to athena's message carries reply_to_message and message_thread_id for apollo's bot, and the button tap did not reach it; exact fields are in note 4. (2) Apollo gate custom-876514f1 was approved from the Apollo private chat (source telegram in its response and receipt). (3) Launch from the Apollo chat: receiver update 4089955 was a text message, it spawned agent kn (20261227094927), which completed on apollo and answered apollo. (4) Athena at 14:54 UTC: receiver running and connected to Telegram, scheduler running, tg_outbound runs succeed with unsent=0, and its cursor equals its newest notification (35e2d90a, 14:13:43 UTC); nothing has been due there since its services restarted about 14:25 UTC. (5) Both receivers and schedulers are enabled by config 09505b42 in chezmoi. No epic symbols. No code changed in this phase.

## Dependencies

- **Blocks:** [sase-25a.1.4](sase-25a.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-25a.1.5](sase-25a.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.1.md) | [sase-25a.1.1](sase-25a.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@09b291c`](https://github.com/bbugyi200/dotfiles/commit/09b291ca77c87d4c524dc75a8d8a890dfb30d39d) | feat(sase): give apollo its own Telegram bot | [sase-25a.1.1](sase-25a.1.1.md) | 2026-12-26 21:40:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25a.1.1--1][1] | Resume after the setup gate: need phase scope, design file and saved notes | 1 |
| read-by | [agent:sase-25a.1.2][2] | See recorded group facts that affect schema types | 1 |
| read-by | [agent:sase-25a.1.3][3] | Check sibling phase progress and notes that affect routing | 1 |
| read-by | [agent:sase-25a.1.4][4] | What the bot reply tests found | 1 |
| read-by | [agent:sase-25a.1.5][5] | Reply spike results | 1 |
| read-by | [agent:sase-25a.1.6][6] | Dependency notes for phase late | 1 |
| read-by | [agent:sase-25a.1.7][7] | Phase notes 4 to 7 truncated above | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.4/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.5/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.6/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md

<!-- sase:referenced-by:end -->
