# Bead: sase-25a.1.8 — Bring the Mac into the group

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.8` · **Size:** small
**Created:** 2026-12-26 20:51:59 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

mac: create the Mac's bot with Bryan, mute its error reports in Telegram, and turn it on; skipped when include_mac is off.

## Notes

[2026-12-27T21:34:30Z · sase-25a.1.8] MAC PREFLIGHT (turn 1): The switch phase verified every phone check. Both live doctors report correct bots in the same group with privacy off. Shared chezmoi 71af5332 names only athena and apollo, and sase_kellys_mbp.yml has no Telegram overrides. SSH to mac worked with lid open. Its September 3 regular token file is mode 600, .new and telegram_is_enabled absent, no last_sent_ts or update_offset.txt, scheduler running, receiver disabled/stopped. Mac sase-telegram 0.4.37 lacks the doctor command. No source or live config changed. Requesting group feedback and BotFather setup via sase questions with a tested hidden input command. Next verify .new mode, getMe username, privacy and membership without exposing secrets. Use the actual username in chezmoi, preserve existing chime and gateway, silence only Telegram errors on the Mac. Include the Mac sase update before activation in the rollout gate, protect the old token, apply shared config on all three, restart both parts and check doctors. Then verify @mac /list, launch, approval and sleep notice with Bryan. See plan:202612/telegram_every_machine.md. If Telegram drops question buttons (sase-25z), the TUI can answer.

[2026-12-27T21:52:30Z · sase-25a.1.8--1] MAC CONFIG (turn 2): Bryan answered Ready in the TUI. Live read-only checks on the Mac verified @sase_mac_bot, group reading enabled, member of the SASE supergroup, topics off and no webhook. Mode 600 on both the Sep 3 token and .new, no flag or cursors. The Mac already updated to sase-telegram 0.4.38 and doctor is registered (sase update dry run current), so no reinstall needed. Both existing bots passed doctor, and Athena sees kellys-macbook-pro online. Added mac to shared chezmoi sase.yml and enabled the receiver and outbound job with a Mac-only errors rule in sase_kellys_mbp.yml. Verified schema, merged configuration including the deployment checks in three isolated homes, routing and notification delivery including the Mac chime, plus git diff --check, chezmoi keep-sorted and 20 deployment simulations. Staging the gate for all three machines after commit. It backs up the original Mac token as ~/.sase/telegram_bot_token.before-mac-group and refuses to overwrite that backup. If partial, inspect actual state first. Next verify services, doctors and offsets, then ask Bryan for the phone checks for list, launch, approval and the sleep notice. No live changes by this agent yet.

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

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md

<!-- sase:referenced-by:end -->
