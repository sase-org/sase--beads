# Bead: sase-lc — Flake gate counts audit failures from dirty workspaces, so one agent's in-progress edit blocks everyone's check-full

[Bead Pages](../README.md) / sase-lc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.zx--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.zx.md) · **Size:** medium
**Created:** 2026-08-13 16:10:41 EDT · **Closed:** 2026-08-16 00:16:15 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-hl][1] | closed 'done' on 2026-08-08 for a different false-positive mode in reproducible_flake_nodeids (deterministic break on master reported across disjoint diffs). Its proposed 'fails consistently across ALL full runs after some commit' remedy... |
| related | [bead:sase-jq][2] | the tests/test_core_vcs_log.py cluster (5 of my flagged nodes) already has its own dedicated tracking bead with 16 prior corroborations; not duplicating that detail here. |
| related | [bead:sase-ml][3] | different mechanism (dirty-tree audit contamination of flake-baseline store vs. live ~/.sase/procs/runtime state bleeding into gate/ops/launch CLI tests), but both are examples of a live/dirty agent workspace polluting full-suite test re... |
| related | [bead:sase-q2][4] | 'Flake gate counts audit failures from dirty workspaces, so one agent's in-progress edit blocks everyone's check-full'. Same failure shape (one agent's local state degrades every other agent's verification gate) and same misattribution r... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-hl/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jq/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ml/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q2/README.md

<!-- sase:links:end -->

## Description

DISCOVERED while running 'just check-full' for an unrelated TUI change in workspace sase_19 at commit 31b9c62b6805 (2026-08-13T20:03Z). The run's own full pytest lane passed clean (29682 passed, 10 skipped, 0 failures), and only 'just selection-health --fail-on-new-flake' failed.

ROOT CAUSE (proved from the durable store, not inferred): reproducible-flake classification consumes full-run records that were recorded from DIRTY workspace trees, so a source-tree audit that an agent's own uncommitted edits legitimately broke is promoted into shared cross-workspace flake debt and then blocks 'just check-full' for every other agent.

EVIDENCE. tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed was flagged as a reproducible flake on exactly two records in ~/.sase/test-selection/gh_sase-org__sase, and BOTH carry changed_files that overlap the very tree the audit walks:
  - 20260812T230235Z-9f93c3d8c0c5-2782438-full-run.json (workspace sase_12, exit 1, 2 failures) changed_files: src/sase/monitor/, src/sase/plan_chain.py, tests/monitor/, tests/test_plan_chain_roles.py
  - 20260813T194513Z-1004f9eb33d6-2320907-full-run.json (workspace sase_16, exit 1, 2 failures) changed_files: src/sase/monitor/supervise.py, src/sase/monitor/settlement.py, src/sase/monitor/start.py, src/sase/monitor/reconcile.py, src/sase/ace/tui/models/_loaders/_workflow_loaders.py, and 7 more

The audit asserts _path_passing_contexts() == set(_REVIEWED_PATH_PASSING_CONTEXTS) (tests/test_agent_artifact_marker_path_passing_audit.py:111), i.e. an AST scan of src/sase compared against a checked-in reviewed inventory whose entries include 'src/sase/monitor/supervise.py:_read_meta' and the monitor start entries. Editing those files without updating the inventory breaks the audit DETERMINISTICALLY in that workspace. That is correct, intended behavior for the editing agent -- it is not a flake, and it is not a break on master. On a clean tree here the file passes in isolation (2 passed in 13.25s).

The sibling node tests/test_agent_artifact_marker_mutation_audit.py::test_tracked_marker_mutation_sites_are_reviewed failed in the same sase_16 record, confirming the class generalizes to every marker-audit node and, more broadly, to any source-tree audit test.

WHY THIS IS NOT sase-hl: sase-hl (closed done 2026-08-08) covered a DIFFERENT false-positive mode -- a node deterministically broken on master that different workspaces report alongside disjoint diffs -- and proposed distinguishing it by checking whether the node fails consistently across ALL full runs after some commit. That remedy does not help here: these are two isolated failures among many passing full runs, so the dirty-tree case still reads as genuine intermittency under sase-hl's proposed rule. Different root cause, different remediation.

IMPACT: the gate is currently blocking 'just check-full' for every landing agent that hits this node, and the 30-day record retention means a single mid-edit run keeps poisoning the shared gate for weeks after the editing agent has landed or abandoned the change.

SCOPE: decide and implement the correct attribution rule in tests/_test_selection_health.py / tools/selection_health -- for example, do not feed a full-run record's failures into reproducible-flake determination when the record's changed_files overlap the sources a failing audit scans, or record tree-dirtiness on the run record and discount dirty-tree records the way max_failures_per_run already discounts catastrophic runs. Add a regression that reconstructs the two records above and asserts the node is not classified as a reproducible flake.

## Notes

[2026-08-13T20:11:30Z · zx--2] RELATED: sase-hl — closed 'done' on 2026-08-08 for a different false-positive mode in reproducible_flake_nodeids (deterministic break on master reported across disjoint diffs). Its proposed 'fails consistently across ALL full runs after some commit' remedy does not cover the dirty-tree mode described here. Read it before designing the attribution rule so the two fixes compose.

[2026-08-13T20:12:23Z · zx--2] RELATED: sase-jq — the standing owner for 'the reproducible-flake gate blocks just check-full'. sase-jq tracks the test_core_vcs_log/test_contract_manifest nodes via host-contention flakiness; this bead covers a distinct poisoning source feeding the same gate. Fixing this one shrinks, but does not empty, the set sase-jq sees.

[2026-08-14T23:55:41Z · sase-m6.3] RELATED: sase-jq — the tests/test_core_vcs_log.py cluster (5 of my flagged nodes) already has its own dedicated tracking bead with 16 prior corroborations; not duplicating that detail here.

[2026-08-16T03:50:16Z · sase-mi.7] CLOSEOUT sase-mi.7: dirty-tree flake attribution is verified through tests/test_selection_health_tool.py, tests/test_test_selection_health*.py, and tests/test_run_pytest_health.py (85 passed). tools/selection_health --fail-on-new-flake no longer reports the marker-audit node from this task; the current durable gate fails only on unrelated tracked nodes sase-mp and sase-j7. Acceptance for excluding attributable dirty source-audit failures is met.

[2026-08-16T04:16:15Z · sase-mi.land] Fixed by epic sase-mi phase 3 (commit 6f3d84736). ChangeSet.tree_dirty is plumbed through the full-run health record store (plugin request, FullRunRecord, load_records, full_run_record) as a tri-state that keeps unresolved as unresolved and never infers clean. _is_attributable_dirty_failure in tests/_test_selection_health_correlation.py requires positive proof before discounting a failure -- an explicitly recorded tree_dirty is True plus a changed path inside the exact root the failing audit scans, per the hand-maintained _SOURCE_AUDIT_SCAN_ROOTS registry -- so clean-tree intermittency, disjoint dirty changes, unresolved flags, unregistered nodes, and the max-failures-per-run cutoff all keep their old behavior. tools/selection_health reports the excluded count and nodeids so the discount stays auditable. Both of this bead's evidence records are encoded as regressions. Verified by the landing agent at HEAD daf933aa5: tests/test_test_selection_health_correlation.py and tests/test_selection_health_tool.py pass (47 tests), and a live just selection-health --fail-on-new-flake no longer names test_tracked_marker_path_passing_sites_are_reviewed or its mutation-audit sibling -- the only two nodes now over baseline are tests/ace/tui/test_top_bar_order.py::test_override_pills_keep_narrow_top_bar_in_bounds (task sase-mp) and tests/test_config_cache.py::test_clear_config_cache_forces_reload (epic sase-j7), both separately owned. Landing also closed a gap this fix opened while the epic was in flight: commit ac5d95810 added tests/test_proc_submission_static_invariants.py, an AST audit over all of src/sase, after phase 3 curated the registry; it is now registered with a regression test, and a new guard test fails if any registered audit file is ever renamed or split away.

[2026-08-25T21:59:59Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-hl

[2026-08-25T22:00:00Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-jq

[2026-08-25T22:00:01Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-jq

## +1 Evidence

> **+1** by `zy--2` · 2026-08-13 17:10:54 EDT
> **Observed since:** 2026-08-13 17:06:02 EDT
>
> Independent reproduction while verifying the unrelated phantom_starting_agent_rows plan (workspace sase_13, 2026-08-13T21:05Z, after commit 15cdba4aa): 'just check-full''s test-cost lane passed clean (29700 passed, 10 skipped, 0 failures), and the follow-up 'just selection-health --fail-on-new-flake' failed naming tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed among 9 reproducible-flake nodes -- matching this bead's exact node and dirty-workspace-poisoning mechanism.

> **+1** by `sase-lb.1.land--1` · 2026-08-14 14:03:24 EDT
> **Observed since:** 2026-08-14 13:55:00 EDT
>
> Independently reproduced while landing epic sase-lb.1 (plan 202608/lane_baseline_inheritance.md) via monitored 'just check-full' (workspace sase_11, run 2026-08-14T17:17:54Z-17:54:46Z). Every lint gate, SASE validation, committed-plan validation, and the full pytest test-cost lane passed clean (0 failures); only the final 'just selection-health --fail-on-new-flake' gate failed, naming tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed among 15 reproducible-flake node IDs. The node passes in isolation locally. This corroborates the dirty-workspace-record-store mechanism this task already root-caused: my own workspace tree is clean (no uncommitted src/sase/monitor edits), so the flag is inherited cross-workspace record-store debt, not a live break here.

> **+1** by `sase-m6.3` · 2026-08-14 19:55:31 EDT
> **Observed since:** 2026-08-14 18:02:14 EDT
>
> Reproduced 2026-08-14 while running 'just check-full' for sase-m6.3 (artifact_entry_identity plan) landing, workspace sase_10. The full pytest lane passed clean (lint/mypy/etc all green, full test-cost suite passed silently); only 'just selection-health --fail-on-new-flake' failed. 16 reproducible flakes named, none touching my changed files (Artifacts/Patch entry-identity work): tests/ace/tui/modals/test_snippet_name_modal.py::test_matches_filter_order_and_tab_completion, tests/ace/tui/test_config_center_state.py::test_save_atomically_replaces_existing_state, tests/ace/tui/widgets/test_prompt_panel_header.py (2 nodes), tests/main/test_project_handler_list_show.py::test_project_handler_imports_in_fresh_interpreter, tests/monitor/test_monitor_start.py::test_start_monitor_promotes_a_bare_lane_and_runs_to_completion, tests/monitor/test_monitor_supervise.py (2 nodes), tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed (matches this bead's own named evidence node), tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop, tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection, tests/test_core_vcs_log.py (5 nodes). Also saw 1 stale recorded node ID (renamed/deleted test, excluded as stale) and 2 eligible full-run records with unresolved commit order sorted last. This blocked check-full from going fully green even though my own change was verified correct.

## Lineage

```mermaid
flowchart TD
    n0["sase-lc: Flake gate counts audit failures from dirty workspaces, so one agent's in-progress edit blocks everyone's check-full [closed]"]
```
