# Bead: sase-252.1.5.1.7 — Recover at startup and on scheduler ticks

[Bead Pages](../README.md) / [sase-252.1.5.1](sase-252.1.5.1.md) / sase-252.1.5.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) · **Assignee:** `sase-252.1.5.1.7` · **Size:** medium
**Created:** 2026-12-26 17:03:58 EST · **Closed:** 2026-12-27 06:27:37 EST
**Plan:** [202612/recover\_waiting\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md)

## Description

service: connect the startup hook and waits job, check readiness, honor the off switch and send one settlement notice.

## Notes

[2026-12-27T11:23:25Z · sase-252.1.5.1.7] For exercise (.8): the parts are sase.reboot.recovery.look_after_boot (service host, before its first child, 10 s at most, starts nobody and uses no network) and recover (the reboot_recovery job in the waits routine: 45 s of work, 2 min timeout). The job fires again at the next tick after it changed ~/.sase/reboot/<host>.json, and otherwise once a minute. One pass settles open launches, goes on with the search, starts due agents (longest untouched first), settles the restart and posts one summary (sender reboot_recovery, key restart:<host>:<restart id>).

Before a start, sase.reboot.readiness.Readiness asks for the network, the Git login for the remote of the project, the provider of the agent and fresh beads. An agent that has to wait keeps its claims, the reason is the note of its row, and no launch is spent. A stopped or canceled agent does not wait for any of that. fakey needs no login and no network, and a checkout without a hosted remote needs no Git login, so a local test passes the checks as they are.

Off switch: the new core fact recovery_off (sase-core) makes a waiting agent stay stopped, so its claims are free again. Boots that end while it is off count as handled without a search, and nothing comes back from them later. Launches that are under way are still settled.

Known limits: there is no time limit on waiting. Until sase reboot status exists, an agent that waits for a login shows only in the log of the job and in the restart record, and the summary comes once nobody waits any more. Outside macOS, a provider that names login files counts as logged out if none of them and no key variable is there. The prose in docs/reference/automation is left to .8, which also has to add reboot_recovery to the waits table.

[2026-12-27T11:23:34Z · sase-252.1.5.1.7] Verified: sase tool run check passed in sase (52def01c3af12a369b1206f2844fbb82, every lint gate plus the full test suite) and in sase-core (d5c751e1201e1739f0b767314faf6f19). An earlier sase run (e0551e98d0b81aca00ccf6137955c5d4) had 71,802 passes and 2 failures from one mistake in a new test, fixed since. New tests cover the order at host start, a disk that hangs, trouble with the saved state, offline and refused Git, a provider that is missing or logged out, a login that comes later, a stop and a cancel between ticks, the off switch before, during and after a launch, repeated restarts, a summary that fails, is interrupted or was dismissed, and dry runs. The store, scan, core rules, claims and runner processes in them are real; boots and outside services are simulated. The process tests passed 8 of 8 repeats, four at a time. The real job executable ran in an empty SASE home. No machine was rebooted. The five Justfile rows for this phase are gone.

[2026-12-27T11:27:37Z · sase-252.1.5.1.7] Closed by explicit `sase stitch create -B close` after create_commit landed aca22bcc4a ("feat(reboot): bring waiting agents back after a restart"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-252.1.5.1.7` if more work remains.

## Dependencies

- **Depends on:** [sase-252.1.5.1.3](sase-252.1.5.1.3.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.5.1.4](sase-252.1.5.1.4.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.5.1.5](sase-252.1.5.1.5.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.5.1.6](sase-252.1.5.1.6.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.5.1.8](sase-252.1.5.1.8.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.7/README.md) | [sase-252.1.5.1.7](sase-252.1.5.1.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@cf5e6df`](https://github.com/sase-org/sase-core/commit/cf5e6df872f4d8b45e5a5f7e0c62e8fe3abbad80) | feat(machine-restart): keep agents down while recovery is off | [sase-252.1.5.1.7](sase-252.1.5.1.7.md) | 2026-12-27 06:24:48 EST |
| sase | [`aca22bc`](https://github.com/sase-org/sase/commit/aca22bcc4aecf3e008f504b06deca8613d229386) | feat(reboot): bring waiting agents back after a restart | [sase-252.1.5.1.7](sase-252.1.5.1.7.md) | 2026-12-27 06:26:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--9][1] | See whether the owner of the red Master Gate test knows about it | 1 |
| read-by | [agent:sase-252.1.5.1.5][2] | Need sibling phase notes for claims | 1 |
| read-by | [agent:sase-252.1.5.1.6][3] | Need sibling phase notes and handoffs for replay phase | 1 |
| read-by | [agent:sase-252.1.5.1.7][4] | Check for changes before closing | 3 |
| read-by | [agent:sase-252.1.5.1.8][5] | Sibling phase notes for the exercise phase | 1 |
| read-by | [agent:sase-252.1.5.1.land][6] | Need the child scope and notes | 1 |
| read-by | [agent:sase-252.1.6][7] | Notes that bind the commands phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.7/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.8/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.6/README.md

<!-- sase:referenced-by:end -->
