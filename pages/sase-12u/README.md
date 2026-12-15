# Bead: sase-12u — Closing a follow-up epic never cascades to (or relaunches the land agent of) its parent plan, so zombie epics accumulate

[Bead Pages](../README.md) / sase-12u

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.5.final` · **Size:** large
**Created:** 2026-09-18 08:28:20 EDT · **Closed:** 2026-11-28 02:39:06 EST

## Description

close_one_and_delegated_parent in sase-core cascades a close from a plan bead to its parent only when the parent is a phase. When the parent is a plan (the epic that spawned a follow-up epic), closing the child does not cascade; the bd/land_epic instruction leaves the ancestor walk to the child's land-agent LLM. When that continuation is lost (see sase-12r) or skipped, the parent epic stays in_progress forever. Roughly 29 plan beads are currently in_progress with every child closed (e.g. sase-zu: 7 phases + 1 child epic all closed, epic still open), inside 153 in-progress beads that bury the real stalls. Fix direction per the two overnight-stall reports: rather than a blind plan-to-plan cascade, make the invariant host-owned - a liveness check that relaunches the parent plan's land agent when all children are closed and no land agent is live (belongs in sase-core per the rust-core-boundary rule), plus a one-time report-only pass to triage the existing zombies.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/bead/mutation.rs close_one_and_delegated_parent; src/sase/default_config.yml bd/land_epic ancestor-walk instruction`

Close a follow-up epic whose parent is a plan bead without the land agent completing its ancestor walk; parent stays in_progress (current live example: sase-zu, all children closed, epic open 5d)

~29 zombie epics hide real stalls and hold dependents; fleet bead status is unreadable at 153 in-progress beads

## Notes

[2026-11-28T07:39:06Z · sase-1vn.land] RESOLVED by epic sase-1vn phase sase-1vn.4 through child epic sase-1vn.4.1, with zombie_recovery=relaunch. Commits: sase-core 91380657 and d7416921 (pinned in sase-core-revision.txt), plus sase 96e87d5984, 21bdca56ad, a62aafb718, a5fde6cd11 and 8610438838. Verified by the sase-1vn land agent on master 8610438838.

(1) Detection: a shared Rust predicate (an in_progress plan with a complete descendant tree, every descendant closed, and no session owner) is consumed by the CLI, the TUI stranded badge, and AXE.

(2) Report-only command: `sase bead zombies` (compact/json, -a for all projects). A run from the workspace build at landing time reported 33 zombie(s), 6 unknown, 3 owned, and 88 not-zombie; sase-zu and sase-zn are listed as recovery-eligible historical zombies. Inventories are attached on sase-1vn.4.

(3) Relaunch: the epic_liveness AXE job (default_config waits routine, 60s cadence, 30s budget, at most 1 submission per pass) relaunches only the land agent through the `sase bead work` path. It uses one durable claim per (project, epic, close-event token) with a close-token guard at launch, and closes at or before the per-project arming cutoff stay historical. So existing zombies are report-only, matching the plan.

(4) Nothing closes a plan bead automatically. `sase proc list -a -t epic-recovery` was empty at child landing.

Note: the globally installed `sase` tool (uv tool) predates these commits, so epic_liveness and `sase bead zombies` go live on this host only after a human reinstall (decisions:global-install-is-human-only).

## References

- file:explicit:1eb45f0014c7519cc6731e74

## Lineage

```mermaid
flowchart TD
    n0["sase-12u: Closing a follow-up epic never cascades to (or relaunches the land agent of) its parent plan, so zombie epics accumulate [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cld][1] | Final validation of a top-10 ranked task bead before writing the research report | 1 |
| read-by | [agent:research.4a.cld][2] | Evaluate candidate task beads for next-7 impact ranking research | 1 |
| read-by | [agent:research.4a.final][3] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:sase-1sd.land][4] | Check zombie-epic examples | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->
