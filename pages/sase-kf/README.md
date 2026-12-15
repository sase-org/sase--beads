# Bead: sase-kf — Reduce the sase.ace import graph: 780 modules and ~0.42s of self-time for one 'import sase.ace.tui.app'

[Bead Pages](../README.md) / sase-kf

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-k3.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-k3.6/README.md) · **Size:** xlarge
**Created:** 2026-08-12 14:40:05 EDT · **Closed:** 2026-08-14 10:45:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-fy][1] | closed as canceled on 2026-08-06; it proposed breaking the single 497-module src/sase import cycle to make static test selection precise. Different motivation (selection precision, not ACE startup) and different remediation, but the same... |
| related | [bead:sase-kn][2] | the other half of the remaining startup cost, and the bead sase-k3.6 considered folding this into. sase-kf owns Python import (process_start->on_mount, p50 0.669s, unchanged by epic sase-k3); this bead owns the loader's post-mount 'disk'... |
| related | [bead:sase-kw][3] | 'Reduce the sase.ace import graph' and closed sase-fy 'Break up the 497-module src/sase import cycle' cover the broad cycle-reduction program. This bead is narrower: two module-scope imports whose only uses are function-local, producing... |
| related | [bead:sase-ou][4] | the analogous import-graph reduction task for sase.ace (780 modules / ~0.42s per 'import sase.ace.tui.app'); same class of finding, different package, and its approach is worth reading before splitting sase.core. |
| related | [bead:sase-yk][5] | sase-kf (closed/canceled) tracked the analogous sase.ace import-graph reduction for ACE startup; same finding class, different package and entry point (chop subprocesses, not the TUI) |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-fy/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kn/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kw/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ou/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yk/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-k3.6 (land phase of epic sase-k3, ACE startup critical path); named as follow-up 1 in plans:202608/ace_startup_critical_path.md.

After epic sase-k3 removed persisted diff-badge classification, hidden-row repair, and a double ProjectSpec parse from ACE first paint, Python import is the largest single remaining fixed cost in startup and the one this epic explicitly did not attack.

Measured on athena in workspace sase_11 at master 1f388edee, best of 3 'python -X importtime -c "import sase.ace.tui.app"' runs (host at loadavg ~30/64 cores, so absolute times are inflated):

  modules imported: 2375
  sum of self-times: 1.300 s
  sase.* share: 1661 modules / 0.991 s
  sase.ace.* share: 780 modules / 0.415 s

The same measurement on the pre-epic tree (875f67b74) was 2383 modules / 1.325 s, so phase sase-k3.2's two import-defect fixes removed 8 net modules and a self-time delta inside run-to-run noise. Real-terminal startup telemetry puts process-start-to-on_mount at p50 0.669 s across 9 master sessions, essentially unchanged by the epic.

There is no single slow import: 1,661 sase modules average ~0.6 ms each. The remediation is structural (lazy/deferred imports at the ACE package boundary, splitting eagerly-imported subpackages, or a lazy module proxy), which is why the plan sizes this as an epic with its own design phase rather than a task worker.

Scope requirements from the proposing plan:
- Treat 'python -X importtime' module counts and self-times before/after as the acceptance evidence; do not accept intuition or projections.
- Pair it with a real-terminal capture of process_start_to_on_mount_seconds from ~/.sase/logs/tui_startup.jsonl (see docs/perf_runbook.md, 'Startup telemetry capture') so the import win is confirmed end to end and not just in a synthetic import.
- Keep the subprocess import-graph guard tests added by sase-k3.2 (tests/ace/tui/test_lazy_imports.py) as the pattern for locking in each removal.

The right next step is /sase_plan, not a direct implementation.

## Notes

[2026-08-12T18:40:30Z · sase-k3.6] RELATED: sase-fy — closed as canceled on 2026-08-06; it proposed breaking the single 497-module src/sase import cycle to make static test selection precise. Different motivation (selection precision, not ACE startup) and different remediation, but the same package-layout surface: a plan for this task should decide whether breaking that cycle is a prerequisite, a subsumed deliverable, or out of scope. sase-fy's triage note explicitly says the right next step for it is /sase_plan.

[2026-08-14T14:45:51Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). These are all sase-k3 land-phase follow-ups on a path the epic already fixed -- first paint no longer pays persisted diff-badge classification, hidden-row repair, or the double ProjectSpec parse. What is left here is refinement (import-graph diet, marker atomic-replace + mtime gate, persisting badge classification, cold-cache re-measurement, attributing the loader 'disk' stage), none of it a correctness defect and none with an independent reporter. The one member of this group kept open is sase-kh: hidden index rows are the growth mechanism that makes ACE startup worse every week, and the live store is now 107 MB. Re-file with a +1 and a fresh measurement if any of these becomes the dominant startup cost again.

[2026-08-25T21:59:36Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-fy

## Lineage

```mermaid
flowchart TD
    n0["sase-kf: Reduce the sase.ace import graph: 780 modules and ~0.42s of self-time for one 'import sase.ace.tui.app' [closed]"]
```
