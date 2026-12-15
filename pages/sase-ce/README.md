# Bead: sase-ce — Refresh 6 stale ACE PNG snapshot goldens

[Bead Pages](../README.md) / sase-ce

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 11:20:25 EDT · **Closed:** 2026-08-01 07:17:34 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-14k][1] | Closed; refreshed this same golden among six earlier, so the drift is new since that refresh |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14k/README.md

<!-- sase:links:end -->

## Description

just test-visual fails 6 of 393 cases on a clean master: test_ace_png_snapshots_agents_panel_clan_collapse.py::test_selected_panel_clan_collapse_precedes_status_group_png_snapshot, test_ace_png_snapshots_agents_panels.py::test_agents_sole_selected_panel_png_snapshot, test_ace_png_snapshots_agents_panels.py::test_agents_collapsed_panel_png_snapshot, test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots, test_ace_png_snapshots_agents_tribe_panel.py::test_tribe_panel_display_config_png_snapshot, and test_ace_png_snapshots_agents_tribe_panel.py::test_tribe_panel_four_level_png_snapshots. Proposed by sase-bv.2 and sase-bv.4, which reported 53 failures; the tribe-panel commits 574b7761f and 7e9527c7a have since fixed 47 of them, leaving this residue. Fix: confirm the remaining diffs are the intended tribe-header layout change and then accept them with --sase-update-visual-snapshots.

## Notes

[2026-08-01T11:17:34Z · qv] Closed during open task-bead audit on master d462e97bb. The affected clan/panel/tribe/slow-tools PNG goldens are no longer stale: just test-visual passed 393 tests with 1 skipped, including test_agents_slow_tool_calls_fold_levels_png_snapshots, test_agents_collapsed_panel_png_snapshot, test_agents_sole_selected_panel_png_snapshot, clan-collapse, and tribe-panel snapshots. Prior fix commits include a692be5d7 for golden refresh and e9ae2dbac for slow-tool rendering stabilization.

## Lineage

```mermaid
flowchart TD
    n0["sase-ce: Refresh 6 stale ACE PNG snapshot goldens [closed]"]
```
