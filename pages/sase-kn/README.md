# Bead: sase-kn — ACE agents loader 'disk' stage is p50 2.250s of a 3.284s visible\_ready and no startup budget model attributes it

[Bead Pages](../README.md) / sase-kn

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-k3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-k3.land/README.md) · **Size:** large
**Created:** 2026-08-12 15:13:50 EDT · **Closed:** 2026-08-14 10:45:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1tv][1] | Earlier attribution of the Agents loader disk stage; read before re-measuring |
| related | [bead:sase-kf][2] | the other half of the remaining startup cost, and the bead sase-k3.6 considered folding this into. sase-kf owns Python import (process_start->on_mount, p50 0.669s, unchanged by epic sase-k3); this bead owns the loader's post-mount 'disk'... |
| related | [bead:sase-kh][3] | 4,706 hidden rows of 6,775 (103 MB) in the agent-artifact index. Pruning them would move the Tier-1 cached query portion of this stage (0.280-0.464s), so a fix landing there changes this bead's baseline. |
| related | [bead:sase-ki][4] | persisting the diff-badge signature/result on the index row. Epic sase-k3 moved badge classification off the loader into a deferred pass (417ms min / 643ms p50 / 1035ms max settle, visible rows only); sase-ki would remove that deferred c... |
| related | [bead:sase-kj][5] | owns the cold-cache measurement. Every number in this bead's description is warm-only, so sase-kj could reorder which component of the 'disk' stage dominates. Read its result before committing to a remediation here. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1tv/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kf/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kh/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ki/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kj/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-k3.6 (land phase of epic sase-k3, ACE startup critical path) as a PROPOSED FOLLOW-UP, and filed by sase-k3.land. Deliberately NOT one of the six follow-ups named in plans:202608/ace_startup_critical_path.md -- it is what the epic's re-measurement discovered was left over, which is why sase-k3.6 recorded it on its own bead instead of filing it.

WHAT WAS MEASURED. Epic sase-k3 removed persisted diff-badge classification, hidden-row repair, and a double ProjectSpec parse from ACE first paint. Real-terminal A/B (n=8 at baseline 59967cc06 vs n=9 at master 1f388edee, athena at loadavg ~30/64 cores, 33 agent rows / 532 index rows, initial_tab=agents) moved visible_ready p50 4.573s -> 3.284s and p95 6.327s -> 3.575s. The plan's target was p50 <2s / p95 <2.5s, so it missed by 1.28s / 1.08s even after deflating for host load.

THE GAP. After the epic, the agents loader's 'disk' stage is p50 2.250s of that 3.284s visible_ready -- the single largest remaining cost, and the epic's budget model does not account for it. The model attributed badges (~0.40s) and hidden-row repair (~0.26-0.39s) inside that stage, and both are now gone. Component measurement on athena at 1f388edee: the Tier-1 cached index query is only 0.280-0.464s of the stage, and a full load_agents_from_disk_with_state() call warms to 0.81-0.94s on repeat in the same process. That leaves roughly 1.3-1.9s of first-call loader work -- candidates named by the reporter are the dismissed-bundle snapshot, the Patch snapshot, and normalization/status overrides -- which neither the plan nor any of the three research passes ever measured.

WHY IT MATTERS. This is the next thing to attack if the <2s visible_ready target still matters; nothing else in the remaining follow-up set is anywhere near 1.3-1.9s.

SCOPE. (1) Attribute the 'disk' stage: instrument the loader's first call so each component (dismissed-bundle snapshot, Patch snapshot, normalization, status overrides, Tier-1 query) reports its own span, rather than projecting from static analysis -- the epic's phase 'repair' was under-projected ~4-5x and phase 'axe' over-projected ~6x, so component estimates are not acceptable evidence here. (2) Attack whatever the attribution actually shows. (3) Accept on a real-terminal before/after of visible_ready_seconds from ~/.sase/logs/tui_startup.jsonl per the recipe in docs/perf_runbook.md ('Startup telemetry capture'), not on component sums.

MEASUREMENT CAVEAT INHERITED FROM THE EPIC: every figure above is warm-cache and was captured on a loaded host; see task sase-kj, which owns the cold-cache measurement that could reorder this ranking.

## Notes

[2026-08-12T19:14:12Z · sase-k3.land] RELATED: sase-kf — the other half of the remaining startup cost, and the bead sase-k3.6 considered folding this into. sase-kf owns Python import (process_start->on_mount, p50 0.669s, unchanged by epic sase-k3); this bead owns the loader's post-mount 'disk' stage (p50 2.250s). Same goal, disjoint remediation; keep them separate so neither hides inside the other's acceptance evidence.

[2026-08-12T19:14:24Z · sase-k3.land] RELATED: sase-kj — owns the cold-cache measurement. Every number in this bead's description is warm-only, so sase-kj could reorder which component of the 'disk' stage dominates. Read its result before committing to a remediation here.

[2026-08-12T19:14:35Z · sase-k3.land] RELATED: sase-kh — 4,706 hidden rows of 6,775 (103 MB) in the agent-artifact index. Pruning them would move the Tier-1 cached query portion of this stage (0.280-0.464s), so a fix landing there changes this bead's baseline.

[2026-08-12T19:14:45Z · sase-k3.land] RELATED: sase-ki — persisting the diff-badge signature/result on the index row. Epic sase-k3 moved badge classification off the loader into a deferred pass (417ms min / 643ms p50 / 1035ms max settle, visible rows only); sase-ki would remove that deferred cost rather than this stage's, so the two do not overlap.

[2026-08-14T14:45:51Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). These are all sase-k3 land-phase follow-ups on a path the epic already fixed -- first paint no longer pays persisted diff-badge classification, hidden-row repair, or the double ProjectSpec parse. What is left here is refinement (import-graph diet, marker atomic-replace + mtime gate, persisting badge classification, cold-cache re-measurement, attributing the loader 'disk' stage), none of it a correctness defect and none with an independent reporter. The one member of this group kept open is sase-kh: hidden index rows are the growth mechanism that makes ACE startup worse every week, and the live store is now 107 MB. Re-file with a +1 and a fresh measurement if any of these becomes the dominant startup cost again.

[2026-08-25T21:59:41Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-kf

[2026-08-25T21:59:42Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-kj

[2026-08-25T21:59:43Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-kh

[2026-08-25T21:59:44Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ki

## Lineage

```mermaid
flowchart TD
    n0["sase-kn: ACE agents loader 'disk' stage is p50 2.250s of a 3.284s visible_ready and no startup budget model attributes it [closed]"]
```
