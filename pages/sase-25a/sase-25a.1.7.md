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

## Dependencies

- **Depends on:** [sase-25a.1.2](sase-25a.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-25a.1.6](sase-25a.1.6.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-25a.1.8](sase-25a.1.8.md) ◐ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.7/README.md) | [sase-25a.1.7](sase-25a.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@c6a2273`](https://github.com/bbugyi200/dotfiles/commit/c6a2273c8aea082ec7fd5288cae34f0ecd1592d6) | feat(sase): put apollo's Telegram bot in the shared group | [sase-25a.1.7](sase-25a.1.7.md) | 2026-12-27 12:48:12 EST |
