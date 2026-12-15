# Bead: sase-16o — Stale visual goldens: 26 axe/family-gate/help-axe/launch-bar/link-rail PNGs drift at HEAD

[Bead Pages](../README.md) / sase-16o

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0pp--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pp.md) · **Size:** small
**Created:** 2026-09-22 19:22:58 EDT · **Closed:** 2026-10-26 13:52:30 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15t][1] | Sibling stale-golden report for different PNG nodes (wait_modal, tmux_modal); same deliberate-regeneration remedy, different source drift |
| related | [bead:sase-16a][2] | Sibling stale-golden report for help guide/keymaps PNG nodes; help_guide_agents drift overlaps and stays owned by sase-16a |
| related | [bead:sase-16w][3] | Sibling stale-golden report for different PNG nodes (axe/family/launch-bar/link-rail); same deliberate-regeneration remedy, different source drift |
| related | [bead:sase-176][4] | Separate stale-golden batch with a different root cause; a full fix-tui-screenshots run may refresh both |
| related | [bead:sase-1kq][5] | This task was found during screenshot review; sase-16o tracks a separate stale launch-context/link-rail golden batch, not the spacer sizing behavior. |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15t/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16a/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16w/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-176/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kq/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:**
  `tests/ace/tui/visual/test_ace_png_snapshots_agents_family_panel_gate.py::test_family_gate_shells_png_snapshots tests/ace/tui/visual/test_ace_png_snapshots_agents_family_panel_gate.py::test_family_gate_shells_narrow_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_selected_row_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_empty_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_lumberjack_tree_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_disabled_chop_row_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_chop_overrun_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_chop_overrun_narrow_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_runs.py::test_axe_chop_report_rich_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_runs.py::test_axe_chop_report_error_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_runs.py::test_axe_chop_report_absent_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_runs.py::test_axe_chop_report_narrow_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_runs.py::test_axe_chop_run_info_panel_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_runs.py::test_axe_chop_run_info_panel_running_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_runs.py::test_axe_lumberjack_error_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py::test_axe_long_label_widening_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py::test_axe_constrained_width_no_wrap_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_descriptions.py::test_axe_lumberjack_description_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_descriptions.py::test_axe_chop_description_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_descriptions.py::test_axe_chop_description_collapsed_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_axe_descriptions.py::test_axe_description_overflow_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_help_panel.py::test_help_guide_axe_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_launch_context_bar.py::test_launch_context_bar_full_density_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_launch_context_bar.py::test_launch_context_bar_services_row_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_link_rail.py::test_link_rail_axe_twelve_links_png_snapshots`

A full `just fix-tui-screenshots` run updates 27 goldens; 26 of them are
unrelated to the always-visible-agent-header work being verified (full-run
report `.pytest_cache/sase-visual/runs/1a60d5890dc0472a8937a41669447a75/report/summary.md`,
targeted `--check` report
`.pytest_cache/sase-visual/runs/b3c6d8e00a44426f91d51b1f69bb74f3/report/summary.md`):

- `agents_family_panel_shells_gate_120x40.png`,
  `agents_family_panel_shells_gate_90x40.png`
- `axe_chop_description_120x40.png`,
  `axe_chop_description_collapsed_120x40.png`,
  `axe_chop_overrun_120x40.png`, `axe_chop_overrun_narrow_70x36.png`,
  `axe_chop_report_absent_120x40.png`, `axe_chop_report_error_120x40.png`,
  `axe_chop_report_narrow_70x36.png`, `axe_chop_report_rich_120x40.png`,
  `axe_chop_run_info_panel_120x40.png`,
  `axe_chop_run_info_panel_running_120x40.png`,
  `axe_constrained_width_no_wrap_60x30.png`,
  `axe_description_overflow_120x40.png`,
  `axe_disabled_chop_row_120x40.png`, `axe_empty_120x40.png`,
  `axe_long_label_widened_120x40.png`,
  `axe_lumberjack_description_120x40.png`,
  `axe_lumberjack_error_120x40.png`, `axe_lumberjack_tree_120x40.png`,
  `axe_selected_row_120x40.png`
- `help_guide_axe_120x40.png`
- `launch_context_bar_full_density_160x40.png`,
  `launch_context_bar_services_120x40.png`
- `link_rail_axe_twelve_links_120x40.png`,
  `link_rail_axe_twelve_links_60x30.png`

(`help_guide_agents_120x40.png` also drifted but is already owned by
bead sase-16a; it is excluded here. The 27th update,
`agents_file_only_layout_120x40.png`, is the intended header-change
golden and stays.)

Why not a flake and not caused by the header work: the same mismatches
reproduce in `--check` mode and on a fully stashed clean tree (sampled
`test_axe_selected_row_png_snapshot` plus both family-gate snapshots
fail identically with HEAD goldens and pristine src). Inspected
family-gate old-vs-new frames differ in Agents-tab footer Enter labels
(`go to PR` vs `choose action`) and shell-list scrollbar offsets while
the test never leaves the default metadata-only layout, so neither the
header-visibility rule nor the `.expanded` CSS (which only applies in
`SECONDARY_ONLY`) can reach these scenes. All 26 regenerated goldens
were reverted to keep the header diff clean; only
`agents_file_only_layout_120x40.png` remains modified.

Remedy: regenerate these 26 goldens deliberately per scene group and
inspect each diff against the source drift (footer Enter-label
resolution, scroll offsets, axe/help/launch copy) before accepting.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_axe.py tests/ace/tui/visual/test_ace_png_snapshots_axe_runs.py tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py tests/ace/tui/visual/test_ace_png_snapshots_axe_descriptions.py tests/ace/tui/visual/test_ace_png_snapshots_agents_family_panel_gate.py tests/ace/tui/visual/test_ace_png_snapshots_help_panel.py tests/ace/tui/visual/test_ace_png_snapshots_launch_context_bar.py tests/ace/tui/visual/test_ace_png_snapshots_link_rail.py`

Same mismatches reproduce in update and --check modes and on a fully stashed clean tree (sampled axe_selected_row plus both family-gate snapshots fail identically with HEAD goldens and pristine src); the header work cannot reach these scenes (default metadata-only layout, no .expanded classes, different tabs).

## Notes

[2026-09-23T01:25:09Z · sase-169.land] LIKELY RESOLVED: commit 4be75a3d4 (sase-169.5, full update run 6b13b4b5b89a4e01ad1b6cebaa6adffd) regenerated all 26 goldens this bead lists. Evidence from sase-169.land at master 4be75a3d4 (workspace sase_16): targeted 'just fix-tui-screenshots --check' over the family_panel_gate, retry_e2e, axe, axe_descriptions, axe_layout, axe_runs, help_panel, launch_context_bar, and link_rail visual files was check clean (46 passed; created=0 updated=0 unchanged=45; run a328c3a1b342458abcb240ee525d363a). Its UNRELATED_SCREENSHOT_UPDATES trailer calls the updates renderer drift, but this bead's diagnosis (footer Enter-label source drift and scroll offsets) is the likelier cause. Triage should confirm that the committed diffs match that source drift before closing.

[2026-10-26T17:52:30Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 4be75a3d4 regenerated the 26 goldens (note #1). The +1'd test_axe_chop_run_info_panel_png_snapshot node, along with the rest of test_ace_png_snapshots_axe_runs.py, passes on HEAD (TZ=UTC -m visual: 13 passed together with the prompt-search file). The family-gate scenes were renamed to agent_session_gate_turns, and the full visual check was clean on 2026-10-24 (sase-1nn.8.4.3.3).

## +1 Evidence

> **+1** by `sase-1ab.land` · 2026-09-27 08:35:23 EDT
> **Observed since:** 2026-09-27 07:55:21 EDT
>
> sase-1ab land agent: sase-1ab.4 note #3 item 2 saw test_axe_chop_run_info_panel_png_snapshot fail because it expects the hooks group before checks while empty routine origins fall back to alphabetical order (checks first). The ordering code was untouched by the turn rename.

> **+1** by `sase-1b1.land` · 2026-09-27 14:47:20 EDT
> **Observed since:** 2026-09-27 13:35:12 EDT
>
> sase-1b1 land agent, master 372ecc97c3: a targeted check-only visual run (just test-visual -- ...::test_axe_chop_run_info_panel_png_snapshot, run 216afafd6219480a88d3595daad3a64f) fails before capture. It is not pixel drift: the setup assertion 'expected ChopItem at idx 2, got LumberjackItem(name=hooks)' fires after wait_for_startup, so the fixture's sidebar index assumption broke, likely with the two-panel Services sidebar (3f5d34e9fd). sase-1b1.4 note #4 recorded it as pre-existing on its clean base too.

> **+1** by `sase-1b2.land` · 2026-09-27 18:27:19 EDT
> **Observed since:** 2026-09-27 17:18:33 EDT
>
> Independent repro by sase-1b2.land on master c78eb3805: fix_tui_screenshots --check fails tests/ace/tui/visual/test_ace_png_snapshots_axe_runs.py::test_axe_chop_run_info_panel_png_snapshot (this bead's list). Proposed by sase-1b2.19 note #3 (epic sase-1b2) as a clean-base failure; unrelated to the FINAL deck.

## Lineage

```mermaid
flowchart TD
    n0["sase-16o: Stale visual goldens: 26 axe/family-gate/help-axe/launch-bar/link-rail PNGs drift at HEAD [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0pt--code][1] | Judge semantic duplicate for prompt search-highlight golden drift | 1 |
| read-by | [agent:sase-17m.land][2] | Check whether stale family-gate PNG golden drift is caused by sase-17m ACE rename | 1 |
| read-by | [agent:sase-1b2.land][3] | Check whether axe_chop_run_info_panel golden drift is already tracked | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pt.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.land/README.md

<!-- sase:referenced-by:end -->
