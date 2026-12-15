# Bead: sase-1c2 — Scheduler stop kills in-process chop launch batch with no drain or resume

[Bead Pages](../README.md) / sase-1c2

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.2o` · **Size:** large
**Created:** 2026-09-28 10:33:12 EDT · **Closed:** 2026-11-19 15:37:12 EST

## Description

\## Bug

- **Location:** `src/sase/axe/chop_runner.py` routine SIGTERM handler (`_running = False`) + service-host ~10s SIGKILL of the scheduler process group; unlaunched proposals in `launch_chop_proposals` (`src/sase/axe/chop_proposal_launch.py` / `multi_prompt_launch_execution.py` loop) are neither persisted nor resumed

A scheduler or service-host stop gives a chop's in-process proposal launch loop no chance to drain. The routine's SIGTERM handler only sets `_running = False`, and the host SIGKILLs after about 10 s. Unlaunched proposals are neither persisted nor resumed, so a clan ends up partially launched and then blocks its own chop.

Evidence: athena 2026-09-28 `toobig_split[sase]` chop run `20260928T093200_850344` (routine `run_every`) started launching 61-member clan `toobig-68`; members 1-2 created 09:32:28/09:32:37; user `Q` -> `3/a` at 09:32:53 re-exec'd TUI, new TUI ran `systemctl --user restart sase.service` 09:33:00, old host SIGKILL-stopped by 09:33:11 killing routine mid-launch-loop; 59 launches lost silently. Half-launched clan blocked chop ("inhibited by active agent clan `toobig-68`") until leftovers killed 09:33:42/09:58:17; 09:58:25 run launched complete `toobig-69`. Verified afterwards: no `toobig-68` procs left, both members DONE (dismissed), no workspace/project-file claims, `toobig-69` launching normally. Do not touch athena.

Candidate directions:
- drain or extend the stop grace while a launch batch is active;
- persist remaining proposals for resume;
- add the same guard to `sase scheduler stop`, `sase service restart` and the Services-tab stop/restart actions.

---

\## Bug

- **Location:** `src/sase/axe/chop_runner.py routine SIGTERM + service-host SIGKILL; launch_chop_proposals loop in src/sase/axe/chop_proposal_launch.py`

athena 2026-09-28: toobig_split[sase] run 20260928T093200_850344 launched 2/61 of toobig-68, Q->3/a at 09:32:53, service restart 09:33:00, host SIGKILL by 09:33:11, 59 launches lost, clan blocked chop until manual kill; 09:58:25 run launched toobig-69 cleanly

Partial clan launch silently lost; half-launched clan inhibits its own chop until manual cleanup

## Notes

[2026-11-19T20:37:12Z · sase-1tc.land] Fixed by epic sase-1tc phase sase-1tc.3 (child epics sase-1tc.3.1 and sase-1tc.3.1.6): c6b6da1d2c..d3fcb19562, 150fce3735, 7fead743ab/b188e55ab0 (Rust generation matching at the current core pin). Chop launch batches are journaled at each spawn boundary, resumed idempotently after scheduler/service-host stop, SIGTERM finishes the current launch, clan kills cancel, and interrupted/resumed batches emit durable notices. Evidence: production-shaped acceptance (sase-1tc.3 note #4) 17 subprocess scenarios on ordinary and typed paths incl. k-of-n, spawn-before-ack SIGKILL, second restart launches 0, clan kill discard; disposable demo 1 then 3 then 0. ToolRuns f901dd4e9b90438ba51eab179fd85144 and 2886ed157e17a3680cd65cc611971cf6 succeeded exit 0 (rechecked by sase-1tc.land). sase-1tc.3.1 closed with no epic-symbol entries.

## Lineage

```mermaid
flowchart TD
    n0["sase-1c2: Scheduler stop kills in-process chop launch batch with no drain or resume [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:114--code][1] | Compare this SIGTERM follow-up with the existing in-process runner signal task | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.114.md

<!-- sase:referenced-by:end -->
