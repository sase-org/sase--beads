# Bead: sase-252.1.7 — Pause working agents and continue them

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.7` · **Size:** large
**Created:** 2026-12-26 11:37:12 EST · **Closed:** 2026-12-28 07:46:54 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

pause: add a reboot-labelled hijack hold with a verified snapshot, hold agents cut off while working, continue them in place, and add sase reboot status and resume.

## Notes

[2026-12-28T12:48:09Z · sase-252.1.7.1.land] Closed by the rollup of sase-252.1.7.1 after its landing. Checked against the pause phase of plan:202612/seamless_reboots.md: reboot-labelled hijack holds (old records read as person), snapshots read back in every checkout with 'not saved' on failure, working and finishing turns held after a plain reboot or crash, reboot.continue_after_unplanned false by default, a warning before a hold expires, one continuation through hijack admission with transcript, goal, bead and model, and sase reboot status [-j] and resume NAME | -a. A bare sase reboot prints help. All tests the plan lists exist and pass.
For sase-252.1.8: call sase.reboot.pause.pause_turn(store, restart_id, turn) for each agreed pause, outside the store lock. Use sase.reboot.successor.continue_turn to continue, also when the restart is canceled in the same boot. The Justfile still lists begin_planned_restart for sase-252.1.8, so remove that entry once the command uses it.

## Dependencies

- **Depends on:** [sase-252.1.5](sase-252.1.5.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.8](sase-252.1.8.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.7.md) | [sase-252.1.7](sase-252.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | Size up the reboot phases for the release question | 1 |
| read-by | [agent:sase-252.1.7.1.1][2] | Need the parent phase context and notes | 1 |
| read-by | [agent:sase-252.1.7.1.land][3] | Need the parent link | 2 |
| read-by | [agent:sase-252.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.7.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
