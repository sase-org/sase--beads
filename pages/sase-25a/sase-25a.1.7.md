# Bead: sase-25a.1.7 — Move apollo, then athena, into the group

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.7

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.7` · **Size:** medium
**Created:** 2026-12-26 20:51:58 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

switch: configure the group on apollo, confirm it on Bryan's phone, then move the list to the shared config so athena joins.

## Notes

[2026-12-27T17:46:41Z · sase-25a.1.7] SWITCH PROGRESS (turn 1, nothing live changed yet): facts and plan. (a) Installed on both machines: sase 99426f979a has the group schema; sase-telegram 152ca16 lacks 18cc020 (late launches, sase telegram doctor), so sase update runs first; doctor needs its refreshed entry points. (b) Athena's token comes from pass (telegram_sase_bot_token): no ~/.sase/telegram_bot_token there, env var unset, and pass answers at once over ssh; the athena step still has to write the file with mode 600. (c) sase_apollo.yml now holds telegram.group with athena (default) and apollo, chat -1005628588311; checked against the schema and the plugin's own loader and router: exactly one machine acts on each sample, @apolo is answered by athena, kellys_mbp is not listed. (d) get_bot_username() has no caller and get_chat_id() uses the group, so both env maps can go once the section is shared. (e) A chezmoi commit can reach a machine before its gate, through another agent's chezmoi update; load_group() reads the config for every update, so the move then happens without a restart. Gate 1: sase update on both, then apollo alone moves to the group; athena keeps its private chat. Next: Bryan sends @apollo /list and one @apollo launch in the group, then gate 2 moves the section to the shared sase.yml and brings athena in.

[2026-12-27T18:24:28Z · sase-25a.1.7--1] SWITCH PROGRESS (turn 2): gate 1 worked. Both machines run sase-telegram 18cc020; apollo doctor shows @sase_apollo_bot in the group -1005628588311 with nothing to fix, athena still uses its private chat, both receivers run. The athena step is prepared in chezmoi: telegram.group moved from sase_apollo.yml to the shared sase.yml, and the bot name and chat ID env maps are gone from both machine files. Checked with fake homes, before and after: apollo has the same group, athena joins as @sase_athena2_bot and keeps its tasks command, kellys_mbp stays out, exactly one machine acts on each sample (both for @all /list). Athena token dry run over ssh: pass answers and getMe says @sase_athena2_bot; the file is not written yet. Gate 2 (staged): needs @apollo /list and one @apollo launch in the receiver log of apollo from update 4089956 on, else it changes nothing (status not_tried); then token file, config on athena, config on apollo, restarts and doctor on both. To go back: revert that chezmoi commit and run chezmoi update on both machines; the revert also restores the env maps. Next: the phone checks of plan step 4.

[2026-12-27T18:24:46Z · sase-25a.1.7--1] PROPOSED FOLLOW-UP: sase job doctor warns about missing SASE_TELEGRAM_BOT_CHAT_ID and SASE_TELEGRAM_BOT_USERNAME on machines in telegram.group — _telegram_checks in src/sase/axe/chop_doctor.py does not know that the group replaces both variables, so athena and apollo now show a false WARN (exit code stays 0).

[2026-12-27T18:25:01Z · sase-25a.1.7--1] PROPOSED FOLLOW-UP: sase-telegram still says the receiver needs the two env variables — the comment in src/sase_telegram/default_config.yml and docs/inbound.md:72 should say that telegram.group replaces them, and credentials.get_bot_username() has no caller.

## Dependencies

- **Depends on:** [sase-25a.1.2](sase-25a.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-25a.1.6](sase-25a.1.6.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-25a.1.8](sase-25a.1.8.md) ◐ · ⧖ 2026-12-26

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

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md

<!-- sase:referenced-by:end -->
