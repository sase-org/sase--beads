# Bead: sase-25a.1.1 — Create apollo's bot and the group, test replies, start the apollo pilot

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.1` · **Size:** medium
**Created:** 2026-12-26 20:51:54 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

setup: walk Bryan through the bot and group, run the go/no-go reply test, then turn on apollo in its own private chat by configuration alone.

## Notes

[2026-12-27T02:12:53Z · sase-25a.1.1] SETUP PROGRESS (turn 1, nothing live changed): asked Bryan for the bot, group and token. Facts checked: (a) the live bot on athena is @sase_athena2_bot; apollo's old ~/.sase/telegram_bot_token (Sep 3) belongs to the unused @sase_athena_bot, so it cannot clash with athena, but it must still be moved aside. (b) athena has no ~/.sase/telegram_bot_token; its token comes from pass (telegram_sase_bot_token). (c) apollo has no telegram_is_enabled flag and telegram_receiver is disabled. (d) Bob colours are athena blue, apollo orange, mac green; the three 640x640 JPGs are registered as explicit image artifacts of this agent. (e) apollo had 15.7 GiB free, under its 20 GiB clone floor, so sase repo open chezmoi and sase-telegram are refused in workspace clones until builds drain; sase disk reap would free under 200 MB. Remaining: steps 2 to 4 of the plan phase.

[2026-12-27T02:38:37Z · sase-25a.1.1--1] SETUP PROGRESS (turn 2): step 2 mostly checked. Apollo bot is @sase_apollo_bot (id 9093731889), athena bot @sase_athena2_bot (id 8629637941) is renamed Athena; both report can_read_all_group_messages=true. Owner id 8990449281. The Apollo bot had an empty update queue although athena refused five group messages (athena update ids 141919326 to 141919332), so the group id and type are still to be read. Chezmoi config for the pilot is written (shared notification rules and telegram routine in sase.yml, per-machine env plus enabled in sase_athena.yml and sase_apollo.yml); config show before and after on athena differs only by the remote-attention rule, the routine description and an explicit enabled: true. Without ~/.sase/telegram_is_enabled both apollo entry points exit at once. Next: gate that runs the reply test (records in ~/.sase/telegram/reply_test/ on apollo) and then starts the pilot only if it passed.

[2026-12-27T03:29:05Z · sase-25a.1.1--2] SETUP PROGRESS (turn 3): the first reply test ended incomplete and the pilot step changed nothing. Cause: Bryan's four 'hi' messages (03:06 UTC, Apollo update ids 4089946 to 4089949) arrived in the Apollo bot's private chat; neither bot got any group message after 21:25 EST, so the group id and type are still unread and Apollo's membership is unproven. Correction to turn 2: config commit 09b291ca is on chezmoi origin but is not installed on apollo or athena yet; the pilot step installs it with chezmoi update on both (no local drift on either). The new gate runs a guided test: the Apollo bot prompts Bryan, points out messages sent to the wrong chat, asks for wrong group settings to be fixed, proves that athena's bot reads plain group messages, then checks the reply and the tap. Simulated in 15 scenarios. Records again in ~/.sase/telegram/reply_test/ on apollo; the pilot still starts only on a pass.

## Dependencies

- **Blocks:** [sase-25a.1.4](sase-25a.1.4.md) ◐ · ⧖ 2026-12-26
- **Blocks:** [sase-25a.1.5](sase-25a.1.5.md) ◐ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.1.md) | [sase-25a.1.1](sase-25a.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25a.1.1--1][1] | Resume after the setup gate: need phase scope, design file and saved notes | 1 |
| read-by | [agent:sase-25a.1.3][2] | Check sibling phase progress and notes that affect routing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.3/README.md

<!-- sase:referenced-by:end -->
