# Bead: sase-25a.1.8 — Bring the Mac into the group

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.8` · **Size:** small
**Created:** 2026-12-26 20:51:59 EST · **Closed:** 2026-12-27 18:57:34 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

mac: create the Mac's bot with Bryan, mute its error reports in Telegram, and turn it on; skipped when include_mac is off.

## Notes

[2026-12-27T21:34:30Z · sase-25a.1.8] MAC PREFLIGHT (turn 1): The switch phase verified every phone check. Both live doctors report correct bots in the same group with privacy off. Shared chezmoi 71af5332 names only athena and apollo, and sase_kellys_mbp.yml has no Telegram overrides. SSH to mac worked with lid open. Its September 3 regular token file is mode 600, .new and telegram_is_enabled absent, no last_sent_ts or update_offset.txt, scheduler running, receiver disabled/stopped. Mac sase-telegram 0.4.37 lacks the doctor command. No source or live config changed. Requesting group feedback and BotFather setup via sase questions with a tested hidden input command. Next verify .new mode, getMe username, privacy and membership without exposing secrets. Use the actual username in chezmoi, preserve existing chime and gateway, silence only Telegram errors on the Mac. Include the Mac sase update before activation in the rollout gate, protect the old token, apply shared config on all three, restart both parts and check doctors. Then verify @mac /list, launch, approval and sleep notice with Bryan. See plan:202612/telegram_every_machine.md. If Telegram drops question buttons (sase-25z), the TUI can answer.

[2026-12-27T21:52:30Z · sase-25a.1.8--1] MAC CONFIG (turn 2): Bryan answered Ready in the TUI. Live read-only checks on the Mac verified @sase_mac_bot, group reading enabled, member of the SASE supergroup, topics off and no webhook. Mode 600 on both the Sep 3 token and .new, no flag or cursors. The Mac already updated to sase-telegram 0.4.38 and doctor is registered (sase update dry run current), so no reinstall needed. Both existing bots passed doctor, and Athena sees kellys-macbook-pro online. Added mac to shared chezmoi sase.yml and enabled the receiver and outbound job with a Mac-only errors rule in sase_kellys_mbp.yml. Verified schema, merged configuration including the deployment checks in three isolated homes, routing and notification delivery including the Mac chime, plus git diff --check, chezmoi keep-sorted and 20 deployment simulations. Staging the gate for all three machines after commit. It backs up the original Mac token as ~/.sase/telegram_bot_token.before-mac-group and refuses to overwrite that backup. If partial, inspect actual state first. Next verify services, doctors and offsets, then ask Bryan for the phone checks for list, launch, approval and the sleep notice. No live changes by this agent yet.

[2026-12-27T23:05:36Z · sase-25a.1.8--2] MAC DEPLOYMENT VERIFIED (turn 3). Gate custom-856215fc-13e2-46ba-8870-b0561f3c8735 answered via TUI at 22:59:10 UTC on Dec 27, enable returned joined and OK for all three. Verified live through 23:05 UTC without repeating any deployment step. Mac backup telegram_bot_token.before-mac-group retains Sep 3 mtime. It and the new active file are distinct, nonempty, regular, single-link, owned by the user and mode 0600. Staged .new absent, enable flag regular 0600. All three merged group sections are identical and match the switched group, owner, default athena and all three bots including mac / kellys_mbp / kellys-macbook-pro. Cached identities match their installed credentials. All three doctors clean with group reading enabled and the correct bot (Mac @sase_mac_bot). Only Mac has telegram false on tab errors. All three on sase-telegram 0.4.38 with scheduler and telegram_receiver enabled and running, zero restarts, no new receiver errors and 5s Telegram routines running with 0 errors after 68+ cycles. Athena sees Mac online. Baseline update_offset.txt before phone checks is absent on Mac (no updates yet), 4089972 on Apollo and 141919353 on Athena. Asking Bryan for @mac /list then one @mac +sase launch to propose a manual JSON-only custom gate titled “Mac phone check”. Look for Mac processing both texts, one launch and the callback, Apollo and Athena leaving both messages alone, and the Mac gate approved with source telegram. The Apollo checklist can be answered via TUI and is separate from that approval. After verification while awake, ask Bryan to let Mac sleep and send @mac /list for the Athena asleep response. Do not put Mac to sleep or close before that check. No new follow-ups so far.

[2026-12-27T23:28:16Z · sase-25a.1.8--3] PROPOSED FOLLOW-UP: Auto-named Telegram launches can lose the name and action buttons on the launch card — Mac receiver logged result.agent_name unset and agent_meta.json poll timed out for PID 54914 at 23:10 UTC Dec 27. The agent did launch as 19--0 and its separate gate worked. Earlier Apollo and Athena launches have the same warning. In sase-telegram inbound_handlers/agent_launch.py, _send_launch_notification omits the keyboard when lookup times out and no directive supplies the name. Check auto-name lookup and test delayed metadata on the launch card.

[2026-12-27T23:28:36Z · sase-25a.1.8--3] MAC AWAKE VERIFIED (turn 4, Dec 27 UTC). Bryan confirmed all three phone checks in Apollo checklist c70f9d6c-490a-417c-8d70-37c21f82b6cf via TUI. Mac alone answered @mac /list (text update 453254229) and spawned one +sase agent (453254230, PID 54914, 19--0 DONE at project gh_sase-org__sase). Mac processed callback 453254231. Custom “Mac phone check” gate 19--gate / custom-9da995a1-72e1-4160-9980-c4fe8e10f0a5 ended answered with no failure. Its decision receipt and response both say source telegram and selected approve, with JSON choice approve at 23:13:12. Apollo logged Leaving a message to another machine twice (4089972–73), as did Athena (141919353–54), neither processed a callback or spawned anything. All three doctors, configs, enabled and running services with zero restarts, Mac backup/flag/identity, Mac-only error rule and chime rechecked. Each Telegram routine ran 323+ cycles with zero errors. Separate launch-name warning noted for land. No live changes. Pre-sleep next offsets Mac 453254232, Apollo 4089974, Athena 141919355. Mac lid open, roost inactive and Athena saw kellys-macbook-pro online. Only sleep phone test remains. Verify Bryan saw Athena reply, compare offsets and receiver logs on Athena and Apollo and check tailscale status --json from Athena before contacting the Mac. The normal log says Leaving a message to another machine even when Athena sends the sleep reply (dispatch calls _explain_asleep after logging). Check warnings and the phone result. Never put Mac to sleep yourself. Only after verification run epic-symbols and close just this phase.

[2026-12-27T23:57:34Z · sase-25a.1.8--4] Mac rollout complete. The live deployment, backup, Mac-only Telegram error suppression and three healthy bots are verified in notes 2–3. Bryan verified Mac alone answered @mac /list and launched one agent, and the Mac receipt confirms the approval came from Telegram (note 5). Bryan requested skipping the physical sleep test in gate 11d2e77e-ca15-40e7-9db7-2133c30ded7e. Live sleep detection and phone delivery remain unobserved. In its place, 61 tests passed in test_machine_status.py and test_group_e2e.py on sase-telegram 0.4.38 (0c82e86). Replayed @mac /list through all three dispatchers in isolation with fake Telegram, test chat/owner IDs, Athena’s deployed machine mappings and its Tailscale status for the relevant peers. With kellys-macbook-pro online only Mac answered. With just its Online flag set false in the copy and Mac delivery queued, only Athena replied to the original post with the exact sleep and 24-hour notice. No reactions or launches while offline. One simulated hour later Mac answered the queued /list once. No machine power or service changes, no live test messages. No epic symbols. Launch-card follow-up remains in note 4 for land.

## Dependencies

- **Depends on:** [sase-25a.1.7](sase-25a.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.8.md) | [sase-25a.1.8](sase-25a.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@32565fc`](https://github.com/bbugyi200/dotfiles/commit/32565fc9c01cba46d144ec626e22ae8b9f737ee9) | feat(sase): add the Mac bot to the Telegram group and keep its errors local | [sase-25a.1.8](sase-25a.1.8.md) | 2026-12-27 16:53:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25a.1.7][1] | Check earlier/later phase notes for phase switch | 2 |
| read-by | [agent:sase-25a.1.7--1][1] | See whether the Mac phase already runs and what it expects from the shared list | 1 |
| read-by | [agent:sase-25a.1.8--1][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.8.md

<!-- sase:referenced-by:end -->
