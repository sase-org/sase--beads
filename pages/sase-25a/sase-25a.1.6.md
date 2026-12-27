# Bead: sase-25a.1.6 — Late launches, sleeping machines, and the group guide

[Bead Pages](../README.md) / [sase-25a.1](sase-25a.1.md) / sase-25a.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.6` · **Size:** medium
**Created:** 2026-12-26 20:51:57 EST · **Closed:** 2026-12-27 12:37:28 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

## Description

late: ask before running a launch that arrives over 15 minutes late, say when a tagged machine is offline, add the three-machine end-to-end tests, and write the group guide.

## Notes

[2026-12-27T17:37:13Z · sase-25a.1.6] For sase-25a.1.7 (switch) and sase-25a.1.8 (mac): docs/group.md in sase-telegram is the setup guide, with the way back. `sase telegram doctor` is new and mounts through the plugin entry point sase_commands, so it only appears once the installed metadata of sase-telegram has been refreshed; an editable checkout that only pulls the code does not have it yet. I did not check whether `sase update` refreshes it. Run doctor on each machine right after the group config is applied: it exits 1 on another bot's token, a bot outside the group, or privacy mode.

Not tried against live Telegram, because no group is configured yet: the late question and its buttons, and the asleep notice. First chance on a phone: tag a machine whose receiver has been stopped for over 15 minutes, start it, and tap Launch now. The asleep notice needs a machine that Tailscale shows as offline, so a stopped receiver alone does not trigger it.

Choices the plan left open: (1) A late bare /kill asks too, although it only opens a picker. (2) Launch now puts the 👀 on the original message; the question itself gets none. (3) The stored message is removed before it runs, so a launch interrupted at that moment is lost, not run twice. (4) A reply to a card of a sleeping machine gets no notice, because the plan names tags only. (5) The asleep text is the same for servers, so an offline apollo is also called asleep. (6) When athena itself is cut off from Tailscale it says nothing, because it would see every machine as offline.

[2026-12-27T17:37:28Z · sase-25a.1.6] Verified in sase-telegram with `sase tool run check` (run 8d4cdbb2dabed22f1c7ab768e9ea74f9): ruff, mypy and 1343 tests pass, 82 of them new.

Late launches: in a group, a message over 15 minutes old that would launch an agent or run /kill, /update or a custom command gets its age and [Launch now] [Discard]; the first tap wins, also when Telegram delivers the message twice. Photos are downloaded only when they launch. Sleeping machines: athena reads tailscale status --json with a three second limit and stays silent when the check fails. End-to-end: tests/test_group_e2e.py sends the same updates through the real dispatcher as athena, apollo and mac, with one stateful fake chat, and counts launches, replies and reactions. Breaking 20 rules on purpose made a test fail each time; one of them passed at first and its test was corrected. Guide: docs/group.md, with README, inbound, outbound and architecture updated; its config example, ID snippet and links were checked.

doctor = yes: `sase telegram doctor` ran read-only on apollo with its live config and showed @sase_apollo_bot, update 4089955 (as in the setup notes) and the last send. No epic symbols. No code changed in sase.

## Dependencies

- **Depends on:** [sase-25a.1.4](sase-25a.1.4.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-25a.1.5](sase-25a.1.5.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-25a.1.7](sase-25a.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.6/README.md) | [sase-25a.1.6](sase-25a.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-telegram | [`sase-telegram@18cc020`](https://github.com/sase-org/sase-telegram/commit/18cc020bfd32234848a3e41bce6c79585fe26a1f) | feat(telegram): ask before late launches and add sase telegram doctor | [sase-25a.1.6](sase-25a.1.6.md) | 2026-12-27 12:38:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25a.1.5][1] | dependent phase scope | 1 |
| read-by | [agent:sase-25a.1.6][2] | Confirm the close | 2 |
| read-by | [agent:sase-25a.1.7][3] | Phase notes needed for phase switch | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md

<!-- sase:referenced-by:end -->
