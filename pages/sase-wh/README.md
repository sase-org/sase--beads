# Bead: sase-wh — test\_config\_center\_logs\_tab\_png\_snapshot fails under full parallel just test-visual, passes in isolation

[Bead Pages](../README.md) / sase-wh

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-w0.land` · **Size:** large
**Created:** 2026-09-04 06:50:57 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/projects_tab_init.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-ct][2] | Retired umbrella for ACE TUI full-parallel-lane flakiness; this is the node-specific bead for the Config Center Logs PNG under that class |
| related | [bead:sase-vo][3] | Sibling flake surfaced by the same sase-w0 landing verification run with the same profile: parallel-only PNG mismatch that wait_for_visual_idle accepted |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/projects_tab_init.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vo/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY phase bead sase-w0.5 ("Documentation, new snapshot scenarios, and bench
baselines", epic sase-w0, plan 202609/unified_updates_tab_1.md) as a PROPOSED
FOLLOW-UP, routed to a task by sase-w0.land on 2026-09-04.

During epic sase-w0's final verification sweep on tree 719275bc8,
`test_config_center_logs_tab_png_snapshot` failed with a large pixel diff when the
full `just test-visual` suite ran under parallel xdist workers, and passed 3/3 in
isolation on the same unchanged tree. Neither this test nor the Config Center Logs
pane was touched by epic sase-w0 (the plugins_browser/Updates merge), so the epic is
not the cause. The Justfile's bench-visual-convergence-flakes recipe comment already
documents a known history of visual-suite convergence flakiness under worker
contention.

Triage should identify which async content of the Logs tab is still converging when
`wait_for_visual_idle` accepts the frame under CPU contention, and add an explicit
semantic wait — the same remedy shape as sase-vo / sase-uy for the commits-pane
siblings. sase-ct (the retired ACE-TUI parallel-flake umbrella) covers the class but
no longer accepts corroboration, so this is the node-specific bead.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_config_center_logs.py::test_config_center_logs_tab_png_snapshot`
- **Repro:** `just test-visual`

Failed with a large pixel diff under the full parallel just test-visual xdist run on clean tree 719275bc8 (2026-09-04); passed 3/3 in isolation on the same tree. Fails only under worker contention; not reproduced serially.

## Lineage

```mermaid
flowchart TD
    n0["sase-wh: test_config_center_logs_tab_png_snapshot fails under full parallel just test-visual, passes in isolation [closed]"]
```
