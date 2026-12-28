# Bead: sase-25a.1.7 — Move apollo, then athena, into the group

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.7` · **Size:** medium
**Created:** 2026-12-26 20:51:58 EST · **Closed:** 2026-12-27 16:30:05 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

switch: configure the group on apollo, confirm it on Bryan's phone, then move the list to the shared config so athena joins.

## Notes

[2026-12-27T17:46:41Z · sase-25a.1.7] SWITCH PROGRESS (turn 1, nothing live changed yet): facts and plan. (a) Installed on both machines: sase 99426f979a has the group schema; sase-telegram 152ca16 lacks 18cc020 (late launches, sase telegram doctor), so sase update runs first; doctor needs its refreshed entry points. (b) Athena's token comes from pass (telegram_sase_bot_token): no ~/.sase/telegram_bot_token there, env var unset, and pass answers at once over ssh; the athena step still has to write the file with mode 600. (c) sase_apollo.yml now holds telegram.group with athena (default) and apollo, chat -1005628588311; checked against the schema and the plugin's own loader and router: exactly one machine acts on each sample, @apolo is answered by athena, kellys_mbp is not listed. (d) get_bot_username() has no caller and get_chat_id() uses the group, so both env maps can go once the section is shared. (e) A chezmoi commit can reach a machine before its gate, through another agent's chezmoi update; load_group() reads the config for every update, so the move then happens without a restart. Gate 1: sase update on both, then apollo alone moves to the group; athena keeps its private chat. Next: Bryan sends @apollo /list and one @apollo launch in the group, then gate 2 moves the section to the shared sase.yml and brings athena in.

[2026-12-27T18:24:28Z · sase-25a.1.7--1] SWITCH PROGRESS (turn 2): gate 1 worked. Both machines run sase-telegram 18cc020; apollo doctor shows @sase_apollo_bot in the group -1005628588311 with nothing to fix, athena still uses its private chat, both receivers run. The athena step is prepared in chezmoi: telegram.group moved from sase_apollo.yml to the shared sase.yml, and the bot name and chat ID env maps are gone from both machine files. Checked with fake homes, before and after: apollo has the same group, athena joins as @sase_athena2_bot and keeps its tasks command, kellys_mbp stays out, exactly one machine acts on each sample (both for @all /list). Athena token dry run over ssh: pass answers and getMe says @sase_athena2_bot; the file is not written yet. Gate 2 (staged): needs @apollo /list and one @apollo launch in the receiver log of apollo from update 4089956 on, else it changes nothing (status not_tried); then token file, config on athena, config on apollo, restarts and doctor on both. To go back: revert that chezmoi commit and run chezmoi update on both machines; the revert also restores the env maps. Next: the phone checks of plan step 4.

[2026-12-27T18:24:46Z · sase-25a.1.7--1] PROPOSED FOLLOW-UP: sase job doctor warns about missing SASE_TELEGRAM_BOT_CHAT_ID and SASE_TELEGRAM_BOT_USERNAME on machines in telegram.group — _telegram_checks in src/sase/axe/chop_doctor.py does not know that the group replaces both variables, so athena and apollo now show a false WARN (exit code stays 0).

[2026-12-27T18:25:01Z · sase-25a.1.7--1] PROPOSED FOLLOW-UP: sase-telegram still says the receiver needs the two env variables — the comment in src/sase_telegram/default_config.yml and docs/inbound.md:72 should say that telegram.group replaces them, and credentials.get_bot_username() has no caller.

[2026-12-27T19:10:44Z · sase-25a.1.7--2] SWITCH PROGRESS (turn 3): gate 2 answered not_tried, but that was a fault in its own check. Both of the test messages from Bryan worked: update 4089956 (@apollo /list) and 4089957 (@apollo launch) ran on apollo, agent ko answered "apollo", and athena logged "Leaving a message to another machine" for both (141919341, 141919342). So "@apollo launches on apollo only" of plan step 4 is checked. The check waited for the "tg_inbound:" summary line, which reaches output.log late; use ~/.sase/telegram/update_offset.txt (last handled update + 1) and the "Processing" / "Leaving a message" lines instead. Athena joined the group at 13:50:17 EST without the gate: a chezmoi update there pulled 71af5332 and its receiver restarted itself. Doctor is clean on both. Still open, in gate 3 (staged): the token file on athena (its token still comes from pass), the config update on apollo (it still has the same group in sase_apollo.yml), and restarts on both. Then the phone checks of plan step 4.

[2026-12-27T19:15:58Z · sase-25a.1.7--3] SWITCH PROGRESS (turn 4): gate 3 returned joined and is verified. On both machines the scheduler and telegram_receiver run, sase telegram doctor shows the own bot in the group -1005628588311 with nothing to fix, and no new errors are in the receiver logs. ~/.sase/telegram_bot_token on athena has mode 600. Bases for the phone checks: update_offset.txt is 4089959 on apollo and 141919343 on athena, so any later update belongs to a phone check or a button tap. Phone checks of plan step 4: "@apollo launches on apollo only" is done; the untagged launch had not been sent at 14:15 EST and is being asked for first through sase questions. Then, one at a time: reply to an apollo card that starts with @athena; plan approval plus PDF on each machine; @all /list and @apolo hi; photo with the caption @apollo; athena receiver stopped (through a gate).

[2026-12-27T19:57:09Z · sase-25a.1.7--4] SWITCH PROGRESS (turn 5): phone check "untagged launches on athena only" is DONE. Update 141919343 was processed on athena, agent 1pr answered "athena", and apollo logged "Leaving a message to another machine" for 4089959. Both doctors are clean and both receivers run. Bases for the next check: update_offset.txt is 4089960 on apollo and 141919344 on athena. Now asking for "a reply to an apollo card that starts with @athena stays feedback on apollo". The question card is itself the apollo card: Bryan taps Custom on it in the group and replies "@athena this answer belongs to apollo". PASS = the gate answer came via telegram with that whole text as custom_feedback, apollo logs "Processing text message", athena logs only "Leaving a message to another machine", and no agent was launched from that text on either machine. An answer typed in the TUI does not count, so ask again then. No PlanApproval card has reached the group from either machine yet, so the plan check needs one harmless test plan per machine. Still open after this: plan approval plus PDF on each machine; @all /list and @apolo hi; photo with the caption @apollo; athena receiver stopped (through a gate).

[2026-12-27T20:31:21Z · sase-25a.1.7--5] SWITCH PROGRESS (turn 6): phone check 2 (reply with @athena to an apollo card) did NOT run yet. Its question card had lost its buttons 2 seconds after it was sent: sase-telegram _question_handled() looks for the old question file names and strips every open question card. sase-25z owns that bug; its plan is approved and its coder sase-25z--code was still queued on athena at 15:29 EST. It is not a fault of the group switch, so nothing is reverted. Bryan answered in the TUI, no text reached either bot. Only question cards are affected, so the remaining checks use custom gates (their buttons stay) until the fix is on both machines. DONE: "a plan can be approved, and its PDF arrives" for apollo: Bryan approved epic plan gate 6c121e5b (agent fleet-49) from Telegram at 15:21 EST (update 4089960, source telegram); tg_outbound sent it with attachment_failures=0, and its plan.md converts to PDF. Both doctors are clean. Bases for the next check: update_offset.txt is 4089961 on apollo and 141919344 on athena. Check 2 is asked again now with a custom gate: PASS = answered via telegram with feedback "@athena this answer belongs to apollo", apollo logs "Processing text message", athena logs only "Leaving a message to another machine", no agent launched. Still open after it: @all /list and @apolo hi (the gate offers them as optional); photo with the caption @apollo; a plan approved from the phone on athena, with its PDF; athena receiver stopped (through a gate).

[2026-12-27T20:55:51Z · sase-25a.1.7--6] SWITCH PROGRESS (turn 7): phone check 2 is DONE. Bryan typed "@athena this answer belongs to apollo" as the reply to an apollo gate card. Apollo took it as the answer (gate custom-93d5c5a9 answered via telegram with that whole text; updates 4089961 callback, 4089962 "Processing text message"), athena logged only "Leaving a message to another machine" for 141919344, and no agent on either machine was launched from it. Both doctors are clean and both receivers run. The optional @all /list and @apolo hi were not sent, and no plan on athena was approved from Telegram yet. Bases for the next checks: update_offset.txt is 4089963 on apollo and 141919345 on athena. Asked now in one card, in this order, and Bryan may stop after any step: @all /list; @apolo hi; a photo with an @apollo caption; an untagged test launch on athena that proposes the plan phone_check.md, which Bryan approves on the phone. That launch uses %q(9, w=0.25) because all 8 runner slots on athena were in use. All four messages were run through the live group settings on both machines first and route as expected. Still open after it: athena receiver stopped (through a gate).

[2026-12-27T21:14:55Z · sase-25a.1.7--7] SWITCH PROGRESS (turn 8): three more phone checks are DONE. (1) "@all /list": both machines logged "Processing text message" (4089963 on apollo, 141919345 on athena). (2) "@apolo hi": athena logged "Explained why nothing ran" (141919346), apollo left it alone (4089964), and nothing was launched. (3) Plan approval on athena: the untagged test launch ran on athena only (141919348, agent 1ps); its plan phone_check.md (gate 9e6323df) went out at 16:11:28 EST with attachment_failures=0, Bryan approved it from Telegram at 16:12 EST (source telegram), and the plan converts to a real PDF there. With apollo's epic approval from turn 6, "a plan can be approved on each machine, and its PDF arrives" is complete. NOT DONE: the photo. Its caption text arrived on apollo as a plain text message (4089965, "Processing text message"), so no photo was attached; agent kp said so. It launched once, on apollo, and athena left it alone (141919347), so

… and 4806 more characters

## Dependencies

- **Depends on:** [sase-25a.1.2](sase-25a.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-25a.1.6](sase-25a.1.6.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-25a.1.8](sase-25a.1.8.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md) | [sase-25a.1.7](sase-25a.1.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@c6a2273`](https://github.com/bbugyi200/dotfiles/commit/c6a2273c8aea082ec7fd5288cae34f0ecd1592d6) | feat(sase): put apollo's Telegram bot in the shared group | [sase-25a.1.7](sase-25a.1.7.md) | 2026-12-27 12:48:12 EST |
| chezmoi | [`chezmoi@71af533`](https://github.com/bbugyi200/dotfiles/commit/71af533286bc1b68c5f6bd49333b8901b4b1073a) | feat(sase): bring athena's Telegram bot into the shared group | [sase-25a.1.7](sase-25a.1.7.md) | 2026-12-27 13:26:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25a.1.7][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-25a.1.7--1][1] | Continue the switch phase after the apollo gate: saved notes and next steps | 1 |
| read-by | [agent:sase-25a.1.8--1][2] | Check rollout steps, shared config and live phone results after previous phase | 1 |
| read-by | [agent:sase-25z--code][3] | Identify the phone check to repeat after both Telegram receivers update | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.8.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25z.md

<!-- sase:referenced-by:end -->
