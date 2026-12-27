# Bead: sase-25a.1.3 — Group config, routing rules, and the token check

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.3` · **Size:** medium
**Created:** 2026-12-26 20:51:55 EST · **Closed:** 2026-12-26 23:07:33 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

routing: add the pure who-acts function, the group config loader, and the startup check that a token belongs to this machine; nothing changes until a group is configured.

## Notes

[2026-12-27T04:07:21Z · sase-25a.1.3] PROPOSED FOLLOW-UP: receiver_identity() is keyed by chat ID, not by bot — moving a machine from its private chat to the group changes the identity, so the legacy durable-proc receiver mode (no service host) could start a second getUpdates reader for the same bot. The service host mode that athena, apollo and the Mac use is not affected. Found by reading receiver.py; not reproduced.

[2026-12-27T04:07:33Z · sase-25a.1.3] Verified in sase-telegram with `sase tool run check` (run 45d78f2c4f72d3f47f7d095c4e682cb9): ruff, mypy and 1102 tests pass. On apollo with its live config and no telegram.group, load_group() is None, getMe is never called, and the chat ID and 8/15 rate limit are unchanged.

For later phases: group.py has load_group(), route(MessageFacts, Group) and Route (verdict, text without the tag, tag). Empty text with a tag means a bare tag. Route replies keep their full text. Call route() on the text after code markers are rebuilt. token_check.check_token() runs before polling and sending. A broken group and a wrong token are the new degraded states group_invalid and bot_mismatch; the receiver and the sending job share one SASE notification for each, and the receiver exits 78.

The loader is strict: IDs must be quoted strings, the group chat ID must be negative, unknown keys are refused, and a machine without a SASE name is refused when a group is set. The Mac's SASE and Tailscale names are not tags. The schema phase had not landed when this closed, so the two were not tested together.

## Dependencies

- **Blocks:** [sase-25a.1.4](sase-25a.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-25a.1.5](sase-25a.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.3/README.md) | [sase-25a.1.3](sase-25a.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-telegram | [`sase-telegram@c177638`](https://github.com/sase-org/sase-telegram/commit/c17763819247a3c1dfb445ce088c28152d7a1370) | feat(telegram): add the shared group's config, routing rules and token check | [sase-25a.1.3](sase-25a.1.3.md) | 2026-12-26 23:08:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25a.1.2][1] | Align telegram.group schema constraints with the routing phase loader | 1 |
| read-by | [agent:sase-25a.1.3][2] | Check for changes to the bead before closing it | 2 |
| read-by | [agent:sase-25a.1.4][3] | What landed in the config/routing phase | 1 |
| read-by | [agent:sase-25a.1.5][4] | Routing rules the replies phase builds on | 1 |
| read-by | [agent:sase-25a.1.6][5] | Dependency notes for phase late | 1 |
| read-by | [agent:sase-25a.1.7][6] | Check earlier/later phase notes for phase switch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.6/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md

<!-- sase:referenced-by:end -->
