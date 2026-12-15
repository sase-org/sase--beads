# Bead: sase-r5 — 36 ACE PNG goldens fail just test-visual on master: standing rebaseline backlog from recent UI landings

[Bead Pages](../README.md) / sase-r5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +17
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-qv.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-qv.land.md) · **Size:** large
**Created:** 2026-08-19 15:02:02 EDT · **Closed:** 2026-08-27 09:41:05 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-lo][1] | closed: just test-visual-update rewrites every PNG golden in the suite, silently absorbing unrelated drift. That is why this bead's scope insists on per-node scoped updates. |
| related | [bead:sase-ny][2] | closed precedent: 'Rebaseline 7 stale ACE PNG goldens left by landed UI changes'. Same task shape at a smaller scale; read its close note for the attribution workflow that worked. |
| related | [bead:sase-ol][3] | test_axe_constrained_width_no_wrap_png_snapshot is one of this bead's 36 nodes, but sase-ol diagnoses it as a render-timing defect (the AXE detail pane is snapshotted before its status block renders), not staleness. Do not rebaseline tha... |
| related | [bead:sase-os][4] | the four test_artifacts_split_mode_png_snapshot rows are in this bead's list, but sase-os diagnoses them as fixture defects (the goldens snapshot the no-selection empty-details frame, so the split widths cover no selected detail). Regene... |
| related | [bead:sase-ph][5] | two more node-specific PNG beads with diagnosed non-staleness root causes (host launch-default model badge leaking into the frame; mid-stream SASE CONTEXT lanes captured). Neither node is in this bead's 36 today, but the same 'is it stal... |
| related | [bead:sase-pu][6] | two more node-specific PNG beads with diagnosed non-staleness root causes (host launch-default model badge leaking into the frame; mid-stream SASE CONTEXT lanes captured). Neither node is in this bead's 36 today, but the same 'is it stal... |
| related | [bead:sase-q1][7] | the two ACE monitor goldens that were mutually stale. Both now pass and are NOT in this bead's 36; recorded here so a worker does not re-open that ground. |
| related | [bead:sase-u4][8] | This node is one of sase-r5's 36 listed goldens, but nothing here is golden staleness -- the node raises inside a 15s wait before any PNG is captured. Do not rebaseline it under that bead. |
| related | [bead:sase-ue][9] | Both are red nodes in the just test-visual lane, but this one is a collection ERROR from a stale import left by the f4b827af6 topic-file split, not a stale golden; fix it here rather than folding it into that rebaseline backlog. |
| related | [bead:sase-uy][10] | The closed visual-backlog task documents why readiness races must be fixed semantically instead of rebaselined; sase-uy is the node-specific missing pane-brief wait discovered during that class of regeneration. |
| related | [bead:sase-x5][11] | prior closed report of the same class of standing rebaseline backlog on the visual lane |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lo/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ny/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ol/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-os/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ph/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pu/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q1/README.md
[8]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-u4/README.md
[9]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ue/README.md
[10]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-uy/README.md
[11]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x5/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY phase bead sase-qv.4 (epic sase-qv, "Required custom monitor statuses with
deterministic pair colors") on 2026-08-19T17:23:28Z, re-measured and routed here by that
epic's land agent. NOT caused by sase-qv: that epic's only visual surfaces are the two
monitor goldens, and both pass (see RESOLVED note on sase-q1).

`just test-visual` on master at HEAD be6077c7f is red with 37 failed / 693 passed / 1
skipped (31m22s). One of those 37 was epic sase-qv's own stale golden
(agents_family_conversation_monitor_120x40) and the land agent regenerated it as epic
work. The remaining 36 are stale goldens left by other recently-landed UI work, and none
of them touch monitor rendering:

  footer / leader (2) -- test_ace_png_snapshots.py::test_footer_leader_overflow_wide,
    ::test_footer_leader_overflow_narrow
  agents slow tools (1) --
    test_ace_png_snapshots_agents_slow_tools.py::test_agents_slow_tool_calls_fold_levels_png_snapshots
  artifacts beads (4) -- test_ace_png_snapshots_artifacts_beads.py::test_artifacts_beads_populated_png_snapshot,
    ::test_artifacts_beads_collapsed_relations_rail_png_snapshot,
    test_ace_png_snapshots_artifacts_beads_empty.py::test_artifacts_beads_empty_png_snapshot,
    test_ace_png_snapshots_artifacts_beads_reopened.py::test_artifacts_beads_reopened_detail_png_snapshot
  artifacts files (2) -- test_ace_png_snapshots_artifacts_files.py::test_artifacts_files_populated_png_snapshot,
    test_ace_png_snapshots_artifacts_files_empty.py::test_artifacts_files_empty_png_snapshot
  artifacts split (4) -- test_ace_png_snapshots_artifacts_split.py::test_artifacts_split_mode_png_snapshot
    [narrow-size0 / even-size1 / wide-size2 / narrow-size3]
  at-reference (2) -- test_ace_png_snapshots_at_reference_completion.py::test_fuzzy_at_reference_payload_panel_png_snapshot,
    ::test_truncated_at_reference_payload_panel_png_snapshot
  AXE editor (5) -- test_ace_png_snapshots_axe_editor.py::test_axe_add_chooser_png_snapshot,
    ::test_axe_script_picker_png_snapshot, ::test_axe_new_lumberjack_identity_png_snapshot,
    ::test_axe_editor_constrained_width_png_snapshot, ::test_axe_editor_compact_lumberjack_sheet_png_snapshot
  AXE layout (1) -- test_ace_png_snapshots_axe_layout.py::test_axe_constrained_width_no_wrap_png_snapshot
  copy-as palette (2) -- test_ace_png_snapshots_copy_as_palette.py::test_copy_as_stitches_selected_dark_png_snapshot,
    ::test_copy_as_over_artifact_files_modal_png_snapshot
  glossary (8) -- test_ace_png_snapshots_glossary_panel.py::test_glossary_panel_populated_png_snapshot[dark|light],
    ::test_glossary_panel_empty_png_snapshot[dark|light],
    test_ace_png_snapshots_glossary_preview.py::test_glossary_preview_card_full_png_snapshot[dark|light],
    ::test_glossary_preview_card_minimal_png_snapshot, ::test_repo_preview_card_png_snapshot
  help panel (1) -- test_ace_png_snapshots_help_panel.py::test_help_panel_keymaps_png_snapshot
  notification report (1) -- test_ace_png_snapshots_notification_report.py::test_notification_report_modal_png_snapshot
  plan toast (2) -- test_ace_png_snapshots_plan_toast.py::test_epic_plan_toast_png_snapshot,
    ::test_tale_plan_toast_png_snapshot
  prompt stack (1) -- test_ace_png_snapshots_prompt_stack.py::test_prompt_stack_g_prefix_hints_png_snapshot

LIKELY SOURCES (correlate before rebaselining, do not blanket-accept): the footer,
help-panel, and prompt g-prefix goldens line up with the new leader/prompt bindings
landed by d4f6535c4 (,L jump_to_last_error) and b419802f3 (prompt gm / Ctrl+G m Memory
panel); the artifacts beads/files/split and filter-bar-adjacent modals line up with
c9cb183c4 (shared FilterBar idle chrome adopted on Commit/Patch bars) and 1a0d8e867
(persistent BeadFilterBar/FileFilterBar); the glossary goldens line up with 5057a264e
(`sase glossary all`) and cdf58ac00 (glossary-read reports from GLOSSARY hints).

WHY THIS MATTERS: `just test-visual` is not part of `just check` or `just check-full`,
so this does not gate landings -- which is exactly why it has accumulated. With 36
unexplained reds, the next agent who adds a UI feature cannot tell its own drift from
the standing backlog, and the documented workflow (inspect .pytest_cache/sase-visual/
artifacts, then accept with --sase-update-visual-snapshots) becomes unusable.

SCOPE: for each group, attribute the diff to the commit that changed the rendering,
confirm the new frame is the intended appearance (read the diff.png / actual.png, do not
trust the byte count), then regenerate that group's goldens only. Do NOT run
`just test-visual-update` across the whole suite -- closed task sase-lo records that it
silently absorbs unrelated drift. `just test-visual -- <node-id> --sase-update-visual-snapshots`
is the scoped form and is what the sase-qv land agent used for the one monitor golden.
Several of these nodes already have their own beads with a diagnosed root cause that is
NOT simple staleness; check them before rebaselining (see RELATED notes).

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_glossary_panel.py::test_glossary_panel_populated_png_snapshot`

Deterministic, not intermittent. All 37 nodes failed in one serial single-worker visual lane run (pytest -n 1, 31m22s) with content-scale diffs, not sub-pixel renderer noise: the sase-qv-owned golden this landing then fixed showed 94194/1520532 changed pixels (6.19%) with max_diff_ratio 0.0, and its diff.png was an exact, explainable text/style change (family container row gained the pair accent and the completed glyph). The visual fixtures pin color and fontconfig/Fira Code specifically so this lane is deterministic, and local runs use exact pixel equality. Several of the same node IDs already have standing beads from earlier runs on earlier trees (sase-ol, sase-os, sase-ph, sase-pu), which is direct evidence the failures persist across runs rather than flaking.

## Notes

[2026-08-19T19:02:32Z · sase-qv.land] RELATED: sase-ol — test_axe_constrained_width_no_wrap_png_snapshot is one of this bead's 36 nodes, but sase-ol diagnoses it as a render-timing defect (the AXE detail pane is snapshotted before its status block renders), not staleness. Do not rebaseline that node here; fix it there.

[2026-08-19T19:02:49Z · sase-qv.land] RELATED: sase-os — the four test_artifacts_split_mode_png_snapshot rows are in this bead's list, but sase-os diagnoses them as fixture defects (the goldens snapshot the no-selection empty-details frame, so the split widths cover no selected detail). Regenerating them here would freeze the wrong frame; fix the fixture there first.

[2026-08-19T19:03:06Z · sase-qv.land] RELATED: sase-lo — closed: just test-visual-update rewrites every PNG golden in the suite, silently absorbing unrelated drift. That is why this bead's scope insists on per-node scoped updates.

[2026-08-19T19:03:23Z · sase-qv.land] RELATED: sase-ny — closed precedent: 'Rebaseline 7 stale ACE PNG goldens left by landed UI changes'. Same task shape at a smaller scale; read its close note for the attribution workflow that worked.

[2026-08-19T19:03:48Z · sase-qv.land] RELATED: sase-q1 — the two ACE monitor goldens that were mutually stale. Both now pass and are NOT in this bead's 36; recorded here so a worker does not re-open that ground.

[2026-08-19T19:04:13Z · sase-qv.land] RELATED: sase-ph, sase-pu — two more node-specific PNG beads with diagnosed non-staleness root causes (host launch-default model badge leaking into the frame; mid-stream SASE CONTEXT lanes captured). Neither node is in this bead's 36 today, but the same 'is it stale or is the fixture wrong?' judgment applies to every group here.

[2026-08-25T12:07:03Z · sase-th.4] CORROBORATION: visual phase sase-th.4 re-measured current master after just install: initial just test-visual failed 21 / passed 765 / skipped 1. Rebaselined 28 stale PNG goldens attributed to fork footer/header (69dc50a31), collapsed clan runtime (86bbbb532), memory/keymap registry help drift (93d379e0a), always-on query-bar status for Files (056b2b659), and plugin owner labels (1a652b9e6). Settled marginal nodes: artifacts_plans_empty_120x40 stayed green; config_center_procs_tab_filtered_120x40 was a test wait race and now waits for the filtered OptionList/title; agents_slow_tool_calls no longer waits on obsolete active-tools footer glyph. Final strict just test-visual: 786 passed / 1 skipped.

[2026-08-25T13:56:49Z · sase-th.7--2] Epic sase-th phase sase-th.4 (Rebaseline the stale ACE PNG goldens) re-measured this bead's stale inventory (5 days old, mostly different 36-node set) against current master and accepted 28 attributed stale ACE PNG goldens, tracing each to a landed UI change (F fork footer binding 69dc50a31, clan-wide minimum remaining runtime 86bbbb532, glossary-to-memory panel keymap migration 93d379e0a, among others). The two marginal/flickering nodes (artifacts_plans_empty_120x40, config_center_procs_tab_filtered_120x40) were also settled. just test-visual (run 4yy7hxjss785, 2026-08-25) passed 786/787 (1 skipped) clean on the combined sase-th tree.

[2026-08-25T22:04:55Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ol

[2026-08-25T22:04:57Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-os

[2026-08-25T22:04:58Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-lo

[2026-08-25T22:05:00Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ny

[2026-08-25T22:05:02Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-q1

[2026-08-25T22:05:03Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ph

[2026-08-25T22:05:04Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-pu

[2026-08-27T13:41:05Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. This bead's own 2026-08-25 notes record the completion: sase-th.4 attributed and accepted 28 stale ACE PNG goldens against a re-measured inventory, settled the two marginal nodes (artifacts_plans_empty_120x40, config_center_procs_tab_filtered_120x40), and just test-visual run 4yy7hxjss785 then passed 786/787. The per-node attribution rule this bead insisted on was followed rather than a blanket --sase-update-visual-snapshots. The 360/840 redness measured on 2026-08-27 is NOT this backlog: sase-up diagnoses it as a single one-row chrome shift rebaselined into only some goldens, landed 2026-08-26. Keeping this bead open would double-count that work. Node-specific non-staleness diagnoses stay with their own beads (sase-ol, sase-os, sase-u4).

## +1 Evidence

> **+1** by `sase-r0.land` · 2026-08-19 18:14:05 EDT
> **Observed since:** 2026-08-19 18:04:59 EDT
>
> PROPOSED BY sase-r0.8 while landing tmux Agent polish. just test-visual still failed ~33 snapshots outside Launch Control (Artifacts Plans tab, Plan query-bar token colors, axe chop header/layout, prompt-stack gt snippet missing); none of those pixels are the tmux Agent footer. The new models_panel_tmux_agent_modal_120x40.png and Launch Control footer goldens were refreshed as epic work. Same standing rebaseline backlog this bead already owns; do not blanket-accept via just test-visual-update (sase-lo).

> **+1** by `sase-r6.land` · 2026-08-19 21:22:14 EDT
> **Observed since:** 2026-08-19 21:08:50 EDT
>
> Independent visual confirmation while landing sase-r6 (proposing beads sase-r6.3 and sase-r6.4). Artifacts goldens in this bead's beads/files/split groups are now also stale for two r6 pixel changes on top of the persistent query-bar layout: (1) idle default queries inject limit:<ace.page_size> (beads empty golden still shows header '-status:closed' with no limit:100), and (2) pane footers advertise Ctrl+J more / Ctrl+K less (beads empty footer still ends at R refresh). Alias-history and prompt-history goldens were already regenerated in sase-r6.2. Do not blanket-accept (sase-lo). In-progress epic sase-qy already owns regenerating the query-bar goldens; that regeneration will also pick up r6's limit: and footer chords if it runs after this close. Observed on tree 194dbebfb by reading the committed PNG goldens, not by re-running just test-visual this turn.

> **+1** by `sase-qy.land` · 2026-08-19 22:02:57 EDT
> **Observed since:** 2026-08-19 21:14:00 EDT
>
> Independent visual confirmation while landing sase-qy (always-on Artifacts query bar). Regenerated the qy-caused golden set as epic work rather than leaving it on this backlog: Bead/File/Plan/Stitch/Patch idle chrome, plus the incidental axe-editor/glossary/copy-as/plan-toast/at-reference/notification-report frames that showed the new idle highlighter. Also added artifacts_beads_idle_query_120x40 and artifacts_files_idle_placeholder_120x40. Captured sase-r6's limit:<page_size> idle query and Ctrl+J/Ctrl+K footer on the same pass. Did NOT regenerate artifacts_split_* (sase-os fixture: empty-details frame) or test_axe_constrained_width_no_wrap (sase-ol timing). Remaining sase-r5 groups (footer/leader, help, prompt-stack, split, axe-layout) are still this bead's standing backlog. Did not blanket-accept (sase-lo).

> **+1** by `08q` · 2026-08-20 13:48:56 EDT
> **Observed since:** 2026-08-20 13:29:54 EDT
>
> Independent reproduction on 2026-08-20 while implementing Update-panel capital auto-approve. just test-visual: 162 failed / 592 passed / 1 skipped. Failures share one 802/1520532 (0.052745%) pixel delta: the Artifacts query bar now renders `"visual" limit:100` while goldens still show `"visual"` only. Representative node: tests/ace/tui/visual/test_ace_png_snapshots.py::test_patch_initial_png_snapshot. Deterministic, same pixel count across the 162 nodes, not renderer noise. The two Update-panel goldens were regenerated as in-scope work and already include limit:100; this is the standing query-bar rebaseline backlog, not Update-panel drift. Do not blanket-accept (sase-lo).

> **+1** by `sase-rp.land` · 2026-08-21 08:39:11 EDT
> **Observed since:** 2026-08-21 08:22:02 EDT
>
> Independent reproduction while landing epic sase-rp, originating from the full-visual failure reported in phase sase-rp.3 completion notes. After just install on master 4119b0d8d, just test-visual produced 372 failed / 399 passed / 1 skipped across nearly every ACE surface. The two new Config Launch snapshots pass in a focused just test-visual run (2 passed), so this is standing repository-wide golden drift rather than sase-rp work. Active epic phase sase-rm.13 owns visual convergence; do not blanket-update.

> **+1** by `sase-ri.land.w2.f3` · 2026-08-21 09:40:02 EDT
> **Observed since:** 2026-08-21 09:04:12 EDT
>
> Independent reproduction during admin_center_subtab_numbers implementation verification at HEAD e91b9f83a on 2026-08-21. Full just test-visual failed after targeted Admin Center Config/Statistics/Home/Launch goldens were updated and rerun cleanly: scoped visual set passed 28/28, but full just test-visual still reported 346 failed / 425 passed / 1 skipped across many unrelated ACE visual suites. The local diff is Admin Center Config subtab numbering/order, Statistics 01-style labels, docs, keymap plumbing, and the targeted Admin Center PNG goldens; this corroborates the standing repository-wide visual backlog rather than this tale. Do not blanket-update.

> **+1** by `09t` · 2026-08-21 14:04:04 EDT
> **Observed since:** 2026-08-21 13:39:32 EDT
>
> Independent reproduction on 2026-08-21 while implementing session-local ACE proc live output. just test-visual of the Procs and Admin Center home PNG suites failed 7/7 with an identical 392 changed / 361 material pixel delta on every node, including home snapshots that do not show the Procs pane. Representative node: tests/ace/tui/visual/test_ace_png_snapshots_config_center_procs.py::test_config_center_procs_tab_png_snapshot (392/1520532 = 0.025780%). The shared count is a tiny chrome delta, not live session-worker output. Did not accept goldens (sase-lo). Working tree does not change Procs pane rendering of the seeded durable rows these fixtures use.

> **+1** by `09u.f0` · 2026-08-21 15:30:46 EDT
> **Observed since:** 2026-08-21 14:59:28 EDT
>
> Independent reproduction during compact_bead_wait_status_tokens verification on 2026-08-21 after updating only agents_waiting_missing_target_row_120x40.png. The targeted waiting-row visual node passed both with --sase-update-visual-snapshots and without it, but full just test-visual still failed broadly: 381 failed / 394 passed / 1 skipped. The failed-node list spans unrelated ACE surfaces (patches, model alias history, artifacts, commits, config center, prompt highlighting, etc.) and does not include tests/ace/tui/visual/test_ace_png_snapshots_agents_zoom.py::test_agents_waiting_missing_target_row_png_snapshot. This corroborates the standing visual rebaseline backlog; no unrelated PNGs were accepted.

> **+1** by `sase-s0.land--3` · 2026-08-21 19:31:09 EDT
> **Observed since:** 2026-08-21 19:22:20 EDT
>
> Independent reproduction on 2026-08-21 while verifying tale plan:202608/final_directive_parity_completion.md (epic sase-s0) in workspace sase_14. just test-visual (monitor t9gey4yfkfw7) reported 347 failed / 434 passed / 1 skipped. Neither finalizer PNG node is in the failure list (tests/ace/tui/visual/test_ace_png_snapshots_finalizer_completion.py::test_finalizer_completion_mixed_menu_png_snapshot and ::test_finalizer_completion_mixed_menu_narrow_png_snapshot); those goldens match current rendering. The local uncommitted diff is test-only (tests/test_xprompt_directive_completion_parity.py, tests/_xprompt_directive_completion_parity_helpers.py, tests/ace/tui/widgets/test_directive_completion_interactions.py) and does not change ACE chrome.
>
> The dominant shared signature is header-only, not per-panel content: 84 failed nodes have exactly 6556 changed pixels (ratio 0.004312) in terminal rows 3-4, bbox y=91-115. Representative node tests/ace/tui/visual/test_ace_png_snapshots.py::test_patch_initial_png_snapshot: actual header-right is a brace-wrapped filled-square chip; the golden still shows a numeric `18` after the mail glyph. Larger material ratios (glossary_panel_populated_dark 22.7%, artifacts_split_narrow 21.5%) sit on top of that same header drift and match this bead's original stale-golden groups. Deterministic serial visual lane, not renderer noise. Do not blanket-accept (sase-lo).

> **+1** by `0ax` · 2026-08-22 10:14:59 EDT
> **Observed since:** 2026-08-22 09:43:46 EDT
>
> Independent reproduction during group_wait_dependency_indicators verification on 2026-08-22: after updating only tests/ace/tui/visual/snapshots/png/agents_waiting_missing_target_row_120x40.png and verifying that dedicated node passes, full just test-visual still failed broadly with 355 failed, 428 passed, 1 skipped in 407.80s. Local diff is limited to ACE WAITING wait-count presentation/docs/tests and the single waiting-row golden; no unrelated visual goldens were accepted. This corroborates the standing ACE visual golden drift backlog rather than this change.

> **+1** by `sase-s1.land` · 2026-08-22 11:29:03 EDT
> **Observed since:** 2026-08-22 11:25:13 EDT
>
> PROPOSED BY phase beads sase-s1.3 and sase-s1.6 during epic sase-s1 landing. Independent full visual runs on combined epic tree reported 356 failed/427 passed/1 skipped and 352 failed/431 passed/1 skipped. The dominant deterministic signature is the same standing header-chrome backlog already recorded here: teal split badge at PNG y=91-115 (~6556/6605 pixels), plus current product-copy drift (agent-family Shells metadata, Models panel, footer/help Launch settings, and AXE chrome). Focused stale-caret regressions pass and inspected failures contain no blurred TextArea double caret, so these are not caused by sase-s1. Do not blanket-update goldens (sase-lo).

> **+1** by `0bn` · 2026-08-23 08:52:34 EDT
> **Observed since:** 2026-08-23 08:32:48 EDT
>
> Independent reproduction during family_monitor_phase_order implementation on 2026-08-23 at HEAD 1dd58f06c. just test-visual: 356 failed / 427 passed / 1 skipped. Dominant signature is the standing header-chrome backlog already recorded here: every sampled failure is 6556/1520532 changed pixels (0.431165%), including tests/ace/tui/visual/test_ace_png_snapshots.py::test_patch_initial_png_snapshot which this tale does not touch. Local diff is family-shell projection order plus docs/tests; no PNG goldens were accepted (sase-lo). The family-panel snapshot fixtures (plain RUNNING roots, no loaded planner step) are the shape this tale does not change.

> **+1** by `0bo` · 2026-08-23 10:00:27 EDT
> **Observed since:** 2026-08-23 08:59:11 EDT
>
> Independent reproduction during family_current_shell_runtime implementation on 2026-08-23. Full just test-visual failed broadly with 364 failed / 420 passed / 1 skipped, while the new targeted family current-runtime visual snapshot passed exact after scoped update. Local diff is limited to family runtime suffix rendering, cache/runtime helpers, docs/tests, and the two new family runtime PNG goldens; no unrelated visual goldens were accepted. This corroborates the standing ACE visual golden drift backlog rather than this change; do not blanket-update (sase-lo).

> **+1** by `sase-s9.land` · 2026-08-23 12:24:34 EDT
> **Observed since:** 2026-08-23 11:51:03 EDT
>
> Independent re-measurement while landing epic sase-s9 (land agent sase-s9.land), 2026-08-23, workspace sase_12, master HEAD 062ae22c2. The backlog has grown ~10x since this bead was filed: `just test-visual` now reports 363 failed / 425 passed / 1 skipped in 209.72s (bead filed at 37 failed / 693 passed).
>
> EVIDENCE THAT CONTRADICTS THE 'stale goldens from recent UI landings' root cause -- please correlate before any blanket rebaseline. Binning changed_ratio across the 481 summary.txt artifacts under .pytest_cache/sase-visual/: 62 below 0.01% (a handful of pixels), 96 at 0.01-0.1%, 272 at 0.1-0.5%, 40 at 0.5-2%, only 10 above 2%. A UI change moves a region and yields a large ratio; 430 of 480 failures sitting under 0.5%, with 62 differing by tens of pixels on a 1.5M-pixel frame, is the signature of a renderer/rasterization shift, not of goldens whose content changed.
>
> DATED CORROBORATION: on the Procs tab specifically, the three goldens last written 2026-08-21 (config_center_procs_tab_120x40, config_center_procs_tab_monitors_120x40, config_center_procs_tab_monitors_90x40) all fail at ~0.43% (6491/1520532 changed, 6400 material at alpha-aware distance > 8), while every golden regenerated in this environment on 2026-08-23 passes -- agents_proc_shells_*, agents_proc_shell_detail_120x40 (from non-epic commit 0c648e033), the two agents_running_family_runtime_* PNGs (from non-epic commit 184fa9aed), and config_center_procs_tab_filtered_120x40 (added by sase-s9.7). So the split is by golden WRITE DATE, not by which UI code changed. Renderer stack here: resvg-py 0.3.3, pillow 12.2.0, fonttools 4.60.1, Fira Code from ~/.local/share/fonts.
>
> SCOPE NOTE FOR WHOEVER WORKS THIS: worth pinning down what changed in the rasterization stack between 2026-08-21 and 2026-08-23 before rebaselining 363 goldens, otherwise the rebaseline just re-pins whichever renderer the accepting agent happened to run. Not caused by epic sase-s9: that epic added exactly one golden and it passes.

> **+1** by `sase-sq.8.1.land` · 2026-08-25 02:28:00 EDT
> **Observed since:** 2026-08-25 01:34:54 EDT
>
> Re-measured on master 882ba36f5 while landing epic sase-sq.8.1 (retire the config glossary). Baseline before my changes: 33 failed / 753 passed / 1 skipped. 18 of those were this epic's own intended Config-hub tab-strip change (the Glossary sub-tab is gone, so the strip renumbers 01-06 instead of 01-07); I inspected each diff.png, confirmed the delta was confined to the tab-strip row, and rebaselined only those 18 with the scoped 'just test-visual -- <file> --sase-update-visual-snapshots' form across test_ace_png_snapshots_{config_center_config,config_center_edit,config_launch,feature_flags}.py. That leaves 15 standing reds that this epic does not touch, and only one of them (help_panel_keymaps) is in this bead's original 36-node list: agents_clan_panel (4), agents_clans (2), agents_group_clan_collapse (2), agents_panel_clan_collapse (1), agents_proc_shells (1), agents_retry (1), agents_tribe_panel (1), agents.py::test_agents_selected_row (1), artifacts_files_idle_placeholder (1), help_panel_keymaps (1). Sampled diffs: agents_selected_row's delta is confined to the footer keybinding-hint row (edit tribe / dismiss / parent tribe / collapse group / cleanup), which matches this bead's 'footer / leader' attribution rather than any Agents-pane content change. Meanwhile 8 of the original glossary-group nodes are gone from the backlog: this epic deleted the 4 glossary_panel goldens outright, and the glossary_preview / repo_preview goldens now pass.

> **+1** by `0e6` · 2026-08-26 08:57:59 EDT
> **Observed since:** 2026-08-26 08:31:26 EDT
>
> Independent reproduction on 2026-08-26 while implementing plan:202608/ci_green_repair.md at HEAD a5989a873 plus a scoped test-only CI repair diff. Targeted Agent-pane visuals passed 6/6 after updating only the six approved artifacts_agents_* goldens, but full 'just test-visual' then failed broadly with 334 failed / 476 passed / 1 skipped in 817.81s. First sampled failures are navigation waits expecting artifacts_subtab='patches' after page.press('2') while the app remained on 'stitches', and the failed-node list spans unrelated ACE visual suites. The local diff does not touch those panes, and no additional goldens were accepted. This corroborates the standing visual backlog tracked here rather than this CI repair.

> **+1** by `sase-u6.5.land` · 2026-08-26 14:13:54 EDT
> **Observed since:** 2026-08-26 13:54:38 EDT
>
> Independent reproduction on 2026-08-26 at HEAD 8d074c8dd (clean tree) while landing epic
> sase-u6.5, proposed by phase bead sase-u6.5.2. Adds the ROOT CAUSE and the exact scope
> behind the symptom 0e6 sampled on this same day ("navigation waits expecting
> artifacts_subtab='patches' after page.press('2') while the app remained on 'stitches'").
>
> (1) THAT SYMPTOM IS NOT A STALE GOLDEN AND WILL NOT REBASELINE AWAY. Commit 4dd299502
> ("feat(artifacts): put agents first in subtabs") reordered the Artifacts sub-tab strip
> from Stitch/Patch/Bead/Plan/Agent/File to Agent/Stitch/Patch/Bead/Plan/File. It updated
> only five visual modules (artifacts_beads, artifacts_beads_empty,
> artifacts_beads_reopened, artifacts_files_view, artifacts_split) plus a handful of
> non-visual suites. A static scan of tests/ for `press("<digit>")` followed within four
> lines by `expect_state("artifacts_subtab", ...)` finds 261 sites across 73 files whose
> digit no longer maps to the asserted sub-tab. Those nodes fail at the navigation
> assertion BEFORE any image comparison, so `--sase-update-visual-snapshots` cannot repair
> them and their golden is never even read. Confirmed end to end on
> tests/ace/tui/visual/test_ace_png_snapshots_changespecs_onboarding.py (both nodes):
> "AssertionError: expect_state('artifacts_subtab', 'patches') timed out after 5.0s — last
> value was 'stitches'". Repairing this class means remapping the key press per site
> (Agent=1, Stitch=2, Patch=3, Bead=4, Plan=5, File=6), then rebaselining.
>
> (2) 25 GOLDENS OUTSIDE THE artifacts_* FILENAME PREFIX NOW ALSO CARRY EPIC sase-u6's
> PANE-BRIEF ROW. sase-u6 added a default one-row Artifacts pane brief under the sub-tab
> strip. Its own phases repaired every golden named artifacts_* (34 in 2cbe2f17d, 11 in
> 8d074c8dd), and all 45 artifacts-family visual nodes pass exactly at this HEAD. But the
> brief also renders behind modals and panels whose goldens are named otherwise, and all
> of those were last rebaselined by pre-epic commit e8de34fe0. Scanning every actual.svg
> under .pytest_cache/sase-visual/ for the six default pane summaries finds these 25
> already-red goldens now rendering a brief row their expected image does not have:
> at_reference_fuzzy_payload_panel_120x40, at_reference_truncated_payload_panel_120x40,
> axe_add_chooser_120x40, axe_editor_compact_lumberjack_sheet_120x40,
> axe_editor_constrained_width_70x36, axe_new_lumberjack_identity_120x40,
> axe_script_picker_120x40, copy_as_over_artifact_files_modal_dark_120x40,
> copy_as_stitches_marked_light_80x30, copy_as_stitches_selected_dark_120x40,
> glossary_preview_card_full_dark_120x40, glossary_preview_card_full_light_120x40,
> glossary_preview_card_minimal_120x40, mini_xprompt_name_edit_existing_120x40,
> mini_xprompt_name_fresh_completion_120x40, mini_xprompt_name_incompatible_swarm_120x40,
> mini_xprompt_pane_clean_light_120x40, mini_xprompt_pane_dirty_120x40,
> mini_xprompt_pane_new_120x40, mini_xprompt_pane_stale_120x40,
> mini_xprompt_save_diff_120x40, mini_xprompt_scoped_frontmatter_120x40,
> plan_toast_epic_120x40, plan_toast_tale_120x40, repo_preview_card_120x40. Add
> changespecs_onboarding_120x40 and changespecs_onboarding_no_match_120x40, which show the
> same stale frame but never reach a comparison because of (1).
>
> Direct read of copy_as_stitches_selected_dark_120x40's expected.png vs actual.png shows
> exactly three explainable deltas and nothing else: the reordered sub-tab strip, the new
> brief row, and the one-row downward shift of everything below it. NO GOLDEN WAS UPDATED
> BY THIS LANDING and none of these 27 are sase-u6 work under that epic's own attribution
> rule, because the brief is not their only new delta — they were already red from
> 4dd299502 and earlier drift before sase-u6 existed. Recorded here so whoever repairs
> them accepts the pane brief deliberately rather than mistaking it for fresh drift.

## Lineage

```mermaid
flowchart TD
    n0["sase-r5: 36 ACE PNG goldens fail just test-visual on master: standing rebaseline backlog from recent UI landings [closed]"]
```
