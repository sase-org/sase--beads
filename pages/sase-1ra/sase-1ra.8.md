# Bead: sase-1ra.8 — Orphaned staged monitors settle and crashed members stay listed (sase-1r4, zombie half)

[Bead Pages](../README.md) / [sase-1ra](README.md) / sase-1ra.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.18d](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.18d.md) · **Assignee:** `sase-1ra.8` · **Size:** medium
**Created:** 2026-11-04 17:59:14 EST
**Plan:** [202611/next\_ten\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202611/next_ten_task_beads.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1so][1] | Adjacent orphaned-monitor settlement surface: 1ra.8 settles staged monitors whose adopter died; this bead settles running proc-backed monitors with no pid |
| related | [bead:sase-1v1][2] | Active phase settling orphaned/held staged monitors; must keep the owner-index custody rule this fix touches |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1so/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1v1/README.md

<!-- sase:links:end -->

## Description

staged_zombie: settle a staged monitor whose adopter died into a terminal held or failed state within one reconcile pass, and keep the crashed member row visible in sase agent list -a (sase-1r4 part 2).

## Notes

[2026-11-06T20:45:25Z · sase-1rg.land] COORDINATION (sase-1rg land): sase-1rg.8 (commit 956310b7ad) changed cleanup_staged_monitor(held=True) in src/sase/monitor/start_stage_cleanup.py to KEEP the staged-owner index. The index is deleted only on adoption or discard, and start_stage_persist now records the member artifacts dir in the staged payload as a fallback lookup. sase agent readopt depends on both to find the member of a held monitor handoff. When this phase settles orphaned or held staged monitors into a terminal state, keep that custody rule: do not delete the owner index for a held stage, or readopt regresses to 'staged monitor member is unknown'. Failed-adoption notices (src/sase/axe/staged_handoff_notifications.py) recommend readopt only when saved response and member evidence exist.

## Dependencies

- **Blocks:** [sase-1ra.10](sase-1ra.10.md) ◐ · ⧖ 2026-11-04
- **Depends on:** [sase-1ra.7](sase-1ra.7.md) ✓ · ⧖ 2026-11-04

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.cdx][1] | Verify existing repair ownership and closed prerequisites before recommending further task work | 1 |
| read-by | [agent:research.4a.cld][2] | Need the child scope to decide where the carried-work orphan finding belongs | 1 |
| read-by | [agent:research.4a.grk][3] | Need live next-ten/release epic scopes and whether prior picks are already owned | 1 |
| read-by | [agent:sase-1rg.8][4] | Need related held or orphaned staged monitor custody rules before changing cleanup | 1 |
| read-by | [agent:sase-1rg.land][5] | Check whether sase-1ra.8 already accounts for sase-1rg.8 held-cleanup owner-index change | 2 |
| read-by | [agent:sase-1sd.3][6] | Need live example beads and sase-1ra.8 scope so monitor-ownership does not merge staged-monitor repair | 1 |
| read-by | [agent:sase-1sd.land][7] | Need the child scope for carried_repo reopen guard triage | 1 |
| read-by | [agent:sase-1ux.land][8] | Check whether staged-monitor owner-index leak follow-up from sase-1ux plan is covered by this active phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rg.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rg.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.3/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md

<!-- sase:referenced-by:end -->
