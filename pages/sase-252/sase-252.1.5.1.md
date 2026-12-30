# Bead: sase-252.1.5.1 — Bring waiting agents back in place after a reboot

[Bead Pages](../README.md) / [sase-252.1.5](sase-252.1.5.md) / sase-252.1.5.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) · **Assignee:** `sase-252.1.5.1.land`
**Created:** 2026-12-26 17:03:55 EST · **Closed:** 2026-12-27 14:58:04 EST
**Plan:** [202612/recover\_waiting\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/recover_waiting_agents.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 12 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md

<!-- sase:links:end -->

## Description

A local agent that was waiting or queued comes back once, under its original name with its place and claims intact. If a safe start cannot be proved, the user sees the reason and what to do.

## Notes

[2026-12-27T19:58:04Z · sase-252.1.5.1.land] VERIFIED: read the epic, all 8 phases and their notes, the 8 commits and the 5 sase-core commits. The work is what the phases reported. All 4 restart functions of the plan have production callers: judge_after_restart (reboot/facts.py), open_restart_for_boot and advance_restart (reboot/change.py), restart_is_active (reboot/state.py). The host start calls look_after_boot, and the reboot_recovery job is in the waits routine. No epic symbols are left here or on sase-252.1.5. No memory file was touched. No phase has a NO COMMIT note.

TESTS: sase tool run check passed (ca0c08c50fc82aeeac9464676a08882b). An earlier run (a4db95d5f1c5b8c7732cc36701fbd4e9) had 8 failures that I caused: a deliberate break that proves the new test was still in the tree. On 314a642d83 with the pinned core, 533 focused tests and all 8 end-to-end reboot tests passed. No machine was rebooted; restarts are simulated. The real shutdowns belong to sase-252.1.10. On athena the job reports nothing left to do, in a dry run.

INTEGRATION: reviewed everything that landed since ca55737032. 99426f979a (one bead, worker or swarm) uses the same classifier, so it already leaves returning agents alone; a new test for a worker, a swarm and an older swarm guards that. The new launch value of that commit is sorted for the start file. f5aedc475a, aaf7844031, 3e674406fc and cb7574264a only move code, and the return path is intact. 39ee677b3f (held handoffs) acts on turns that have a result, which recovery never starts. 35a400bf55 fixed the readiness test that had turned Master Gate red.

FOLLOW-UPS:
- .1.2 #1, cleared queue capacity comes back: filed as sase-25u.
- .1.2 #3, symvision without a sase-bob checkout: duplicate of sase-20b, +1.
- .1.5 #2, dismissing an unfinished agent records no stop: declined. dismiss_named_agent has two callers. A restart uses it only for an agent that has a result, and a hijack leaves its own stop request. The Agents tab shows no row for a dead waiting agent, and sase agent kill records the stop.
- .1.5 #5, import gate and package data: duplicate of sase-25h, +1.
- .1.8 #1, epic relaunched under home: filed as sase-25s.
- .1.8 #2, workspace commands drop registry entries: filed as sase-25t.
- .1.8 #3, guide: declined, it is the scope of sase-252.1.11.
- Found while landing: a test race that turned Master Gate red once, filed as sase-25v. sase-1hm got a note that recovery reads waiting.json.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md) | [sase-252.1.5.1](sase-252.1.5.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9656c6a`](https://github.com/sase-org/sase/commit/9656c6a48e16b62a1c429d4b40632d8549885f78) | test(bead): keep a returning agent's bead from starting in another shape | [sase-252.1.5.1](sase-252.1.5.1.md) | 2026-12-27 15:03:29 EST |
| sase--plans | [`sase--plans@f9f40f7`](https://github.com/sase-org/sase--plans/commit/f9f40f73f741f1efbcf16c287fa4c69919986999) | docs(plans): mark the waiting-agent recovery plan as done | [sase-252.1.5.1](sase-252.1.5.1.md) | 2026-12-27 15:04:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--7][1] | Check whether this epic touches the Files deck or the release window | 1 |
| read-by | [agent:sase-252.1.5.1.1][2] | Need epic decisions and sibling phases | 1 |
| read-by | [agent:sase-252.1.5.1.2][3] | Need epic decisions and sibling phase scopes | 1 |
| read-by | [agent:sase-252.1.5.1.3][4] | Need epic decisions and sibling status | 1 |
| read-by | [agent:sase-252.1.5.1.4][5] | Context for phase inventory | 1 |
| read-by | [agent:sase-252.1.5.1.5][6] | Need epic decisions and notes | 1 |
| read-by | [agent:sase-252.1.5.1.6][7] | Check the epic for changed decisions before closing | 2 |
| read-by | [agent:sase-252.1.5.1.7][8] | Check the epic for changed decisions before closing | 2 |
| read-by | [agent:sase-252.1.5.1.8][9] | Parent epic decisions and phase notes | 1 |
| read-by | [agent:sase-252.1.5.1.land][10] | Need the epic scope, children, and linked plan file | 3 |
| read-by | [agent:sase-252.1.6][11] | Child epic layout and notes for the recovery record | 1 |
| read-by | [agent:sase-252.1.land][12] | Need nested epic close notes for landing sase-252.1 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.3/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.4/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.5/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.6/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.7/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.8/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.6/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
