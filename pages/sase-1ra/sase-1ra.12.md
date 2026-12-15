# Bead: sase-1ra.12 — Zombie-epic report and host-owned land-agent liveness invariant (sase-12u)

[Bead Pages](../README.md) / [sase-1ra](README.md) / sase-1ra.12

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.18d](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.18d.md) · **Assignee:** `sase-1ra.12` · **Size:** large
**Created:** 2026-11-04 17:59:15 EST
**Plan:** [202611/next\_ten\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202611/next_ten_task_beads.md)

## Description

zombie_epics: let sase-core see closed children, ship a report-only zombie-epic listing for owner triage, and add a watermarked, rate-limited invariant that recovers a parent's land agent when every child is closed and none is live (sase-12u).

## Notes

[2026-11-13T00:15:03Z · sase-1sd.land] Live zombie-epic example (from the sase-1sd landing, sase-1sd.3 note #4): epic sase-kp ('sase monitor - long-running commands as first-class agent family members') is still IN_PROGRESS with all 12 phases closed and assignee sase-kp.land. Its land monitor sase-kp.land--mon is gone from the name registry, so no live agent owns the landing. The sase-1sd lander took no recovery action (the stalled-epic census is reserved for the owner). Use it as a fixture or acceptance case for the zombie-epic report and the land-agent liveness invariant.

## Dependencies

- **Depends on:** [sase-1ra.11](sase-1ra.11.md) ◐ · ⧖ 2026-11-04

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.cdx][1] | Verify existing repair ownership and closed prerequisites before recommending further task work | 1 |
| read-by | [agent:research.4a.grk][2] | Need live next-ten/release epic scopes and whether prior picks are already owned | 1 |
| read-by | [agent:sase-1sd.land][3] | Check zombie-epic phase scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->
