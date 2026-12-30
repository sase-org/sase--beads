# Bead: sase-252.1.5 — Bring back everything that was waiting

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.5` · **Size:** large
**Created:** 2026-12-26 11:37:11 EST · **Closed:** 2026-12-27 14:58:04 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

waiters: add the startup step and recovery job, and start agents that had not begun work again under the same name, in the same place, exactly once.

## Notes

[2026-12-27T20:01:36Z · sase-252.1.5.1.land] Closed together with its child epic sase-252.1.5.1, whose close note has the evidence. The land agent checked the phase scope: the startup step and the reboot_recovery job exist, and waiting and queued agents start again under the same name, in the same place, exactly once. epic-symbols is clean for this phase. The two rows that are left belong to sase-252.1.8 (begin_planned_restart, judge_before_restart).

## Dependencies

- **Depends on:** [sase-252.1.2](sase-252.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.3](sase-252.1.3.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.4](sase-252.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.6](sase-252.1.6.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.7](sase-252.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) | [sase-252.1.5](sase-252.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | Size up the reboot phases for the release question | 1 |
| read-by | [agent:sase-252.1.5.1.1][2] | Need parent phase context | 1 |
| read-by | [agent:sase-252.1.5.1.2][3] | Need parent phase context | 1 |
| read-by | [agent:sase-252.1.5.1.land][4] | Need the parent link | 2 |
| read-by | [agent:sase-252.1.6][5] | What waiters delivered, for commands | 2 |
| read-by | [agent:sase-252.1.land][6] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.6/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
