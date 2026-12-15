# Bead: sase-13i.4 — Prove panel stability on the live host with traces

[Bead Pages](../README.md) / [sase-13i](README.md) / sase-13i.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ns](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ns.md) · **Assignee:** `sase-13i.4` · **Size:** medium
**Created:** 2026-09-19 10:43:16 EDT
**Plan:** [202609/epic\_tribe\_panel\_flicker.md](https://github.com/sase-org/sase--plans/blob/main/202609/epic_tribe_panel_flicker.md)

## Description

verify-on-athena: restart onto the landed tree, soak under by_status and the standing NOT machine:apollo query, and assert from traces that @epic never unmounts and one apply never publishes N then 0 then N.

## Notes

[2026-09-20T11:32:05Z · sase-13i.4] VERIFY-ON-ATHENA FAILED (not closed): 30-min traced soak of own TUI (v0.17.1+945.g9231c9352, filter NOT machine:apollo, trace ~/.sase/perf/sase-13i.4-soak-tui_trace.jsonl, 81k records). Zero active_search fallbacks; 200 refresh_display_incremental vs 31 refresh_panel_widgets. BUT 2 mid-run (+1 startup) apply-published dips remain: panels 2/agents 13-16 -> panels 1/agents 3 or 6 -> panels 2/agents 16 ~0.4s later (ts 1789902356, 1789903497). Trigger: incomplete apply (source inflight_poll/auto_refresh, fallback status_membership_change, full refresh_display) publishes 3-6 rows though finalize_query_filter yielded ~30; next fleet_refresh restores 16. So a 1-panel apply still exists. Also refresh_panel_widgets spans carry no widget id, so epic widget identity is not assertable from traces. Live interactive TUI PID 1880150 was stale (started Sep 15, pre-fix), not restarted.

[2026-09-20T11:32:38Z · sase-13i.4] PROPOSED FOLLOW-UP: fix residual 2->1->2 panel dip on incomplete status_membership_change apply — display rows drop to 3-6 of ~30 filtered until fleet_refresh; likely projection/proc-shell rows absent from apply roster

[2026-09-20T11:33:04Z · sase-13i.4] PROPOSED FOLLOW-UP: add widget id/identity fields to agents.refresh_panel_widgets trace spans so tribe-stable identity is assertable from traces

[2026-09-20T11:33:42Z · sase-13i.4] PROPOSED FOLLOW-UP: tui_perf.md addition (dual-publication, has_more != removal authority, tribe-stable widget identity); Rust core hardening (single SQLite read txn, index generation, snapshot-authority flag); optional BY_DATE incremental support

[2026-09-20T15:49:53Z · sase-13i.4.f0--code] FINALIZE-PLAN FIX + ATHENA SOAK EVIDENCE (bead NOT closed; see 'Not met' below).

DIAGNOSIS CORRECTION. The plan (finalize_plan_drops_fleet_rows) attributed the 2->1->2 panel dips to the precomputed finalize plan republishing a local-only roster and dropping fleet rows. That defect is real (fixed: row-fingerprint guard + fleet rows projected before planning) but is NOT what caused the dips on athena: under NOT machine:apollo all 28 fleet rows are filtered out on every path. The soak showed the real cause: @epic is made of LOCAL clan containers, and the load-apply path folded the roster first and projected after. project_clan_tree rebuilds a clan container only from member rows it still sees, and a collapsed clan's fold hides every member, so the container (and the whole @epic panel) vanished from any roster published by the inline path. The old plan path masked this (its local-only roster kept the containers); the 3 dips in the earlier soak were the applies whose plan was DISCARDED by the stale token, not the ones that applied it. Evidence: a startup apply with finalize_plan=absent published 6 rows (no epic) while the fleet_refresh reproject a second later, from the same rows, published 7 (epic clan present). Applying step 2+3 alone made it systematic (plan applied every time -> dip on every apply; ~/.sase/perf/sase-13i.4-soak2-attempt1-tui_trace.jsonl, killed after 41s). Fix: the boundary now projects fleet rows and THEN folds (project_and_fold_rosters), which is how _reproject_agents_from_current_mode and _refilter_agents already derive the roster; the load-apply path was the only producer folding first. This deliberately reverses the plan's 'do not change fold/projection order' bullet, which rested on the wrong diagnosis. The repro invariant (visible_roster_omits_unfiltered) does NOT exempt clan containers, so it flags this defect class.

SOAK (sase-13i.4-soak4, ~/.sase/perf/sase-13i.4-soak4-final-tui_trace.jsonl): separate traced 'sase tui' in its own tmux session, real persisted state (filter: NOT machine:apollo, by_status, @default+@epic), 1943s window, 101207 records. Interactive TUI PID 1880150 untouched. Imported tree = HEAD d949f060ef + this uncommitted diff (TUI title v0.17.1+949.gd949f060e.dirty).
- panels 2->1 transitions: 0 (234 refresh_panel_widgets spans; prior soak: 3)
- spans lacking agent-list-panel-epic after it was first seen: 0 of 234
- apply spans 150: finalize_plan applied 137, absent 13 (startup/inline boundaries), discarded 0
- applies pairing with a second finalize: 0
- active_search fallbacks: 0
- agents.finalize_query_filter now reports agents_in/agents_out (old single 'agents' counter dropped; it was the input).
sase bead epic-symbols sase-13i.4: no entries.

NOT MET (bead left open): (1) run was on the uncommitted working tree, not a landed SHA; re-soak once landed. (2) display_full_rebuild on unchanged occupancy keys is NOT zero: 701 full rebuilds, 232 stale_grouping_mode. Pre-existing, not caused by this change: unmodified HEAD under the identical persisted state gave 28 stale_grouping_mode in 204s vs 9 in 207s with the fix.

[2026-09-20T15:50:25Z · sase-13i.4.f0--code] PROPOSED FOLLOW-UP: stale_grouping_mode full rebuilds on every refresh (232 in the 32-min soak; also on unmodified HEAD) — _agent_display_widgets_match_grouping_mode() requires every AgentList._grouping_mode to equal the app mode, but AgentList.render_collapsed() never sets _grouping_mode (only the rebuild path does), so any collapsed/skipped panel widget keeps STANDARD under BY_STATUS and forces display_full_rebuild each time (hypothesis, not yet proven); this blocks the sase-13i 'zero full rebuilds on unchanged occupancy keys' criterion

[2026-09-20T15:50:52Z · sase-13i.4.f0--code] PROPOSED FOLLOW-UP: tui_perf.md addition (route via memory-write): every producer of the published Agents roster must project fleet rows and clan containers BEFORE fold filtering (project_clan_tree discards containers of collapsed clans when given a folded list); a worker-computed finalize plan must be fingerprinted against the rows actually published (PreparedFinalizePlan.input_row_identities)

[2026-09-20T15:51:19Z · sase-13i.4.f0--code] PROPOSED FOLLOW-UP: repo baseline is red independent of this work — mypy: exactly 20 no-untyped-def errors in src/sase/main/ace_tmux.py (10), ace_tmux_session.py (3), ace_tmux_window.py (7) from e89aa2566a; symvision: private imports in src/sase/memory/selector_models.py and src/sase/main/ace_tmux_support.py; failing on clean HEAD: tests/ace/tui/test_app_import_budget.py (3292 modules >= 3290), tests/test_capacity_gate_to_admission.py x2 (land queue_weight None), tests/ace/tui/test_lazy_tier2_reconcile_apply.py::test_changed_query_incomplete_load_after_reconcile_rearms, tests/test_contract_manifest.py (stale manifest, missing test_tool_adoption_report_tool.py), tests/test_fleet_contract_sase_core_rs.py (fleet_contract_schema_version 5 != 4), visual test_queued_clan_counts_png_snapshot queries stale id #agent-list-panel

[2026-09-20T15:51:45Z · sase-13i.4.f0--code] PROPOSED FOLLOW-UP: repro capture gap — clan container rows serialize with raw_suffix=None but their runtime identity uses the clan generation, so any bundle with a visible clan container fails unknown_visible_identity in check_bundle_invariants (auto-check would fire a capture burst on every clan)

[2026-09-20T20:45:37Z · sase-142.4--1] VERIFY-ON-ATHENA (sase-142.4) - NOT CLOSED: hard criterion 'nonzero display_row_insert' FAILED. Landed SHA 7442af7afc8be0f547f6337c756cb296fabf833c soaked in a separate traced TUI (tmux sase142soak, pinned clone, real state: NOT machine:apollo, by_status, @default/@epic/@job with @job collapsed), 2284s window, 136502 trace records, 364 paint frames; user interactive TUI untouched. HOLDS: 0 stale_grouping_mode fallbacks (was 232 of 234 applies); 0 panel-count dips; 0 agents.refresh_panel_widgets spans missing agent-list-panel-epic (52 spans); harness invariants inv1/inv2/inv3a/inv3b/inv4/inv6a/inv6b hold across 20 arrival windows (7 of them @epic); @epic never unmounted. FAILS: display_row_insert=0 successes, 0 declines, 0 try_insert_rows spans - the in-place insert was never even attempted. All 7 @epic arrival frames and all 50 non-startup rebuilds were display_full_rebuild: status_membership_change 22, workflow_tree_change 21, panel_membership_change 7. Cause (source read, 7442af7afc): _try_refresh_agents_display_incremental (_display.py ~300-308) returns False on _by_status_display_membership_changed and diff_touches_workflow_tree BEFORE _try_refresh_agents_display_incremental_impl reaches try_insert_rows; real sase-run agents carry a #git/#gh workflow so arrive as AgentType.WORKFLOW families (rows shown 'home (DONE) x5'), and _is_plain_leaf_row would decline them anyway. CARRY-FORWARD ANSWER: yes, non-stale_grouping_mode rebuilds remain on unchanged panel occupancy: 21 of 50 (status_membership_change 9, panel_membership_change 7, workflow_tree_change 5 at final trace; analyzer criterion passes only under a looser 'reasoned rebuild = explained' reading, the plan's literal wording is NOT met). Evidence: ~/.sase/perf/sase-142.4-soak-tui_trace.jsonl, sase-142.4-analysis.json, sase-142.4-analyze.py, shots epic_baseline_pre_arrivals.png / epic_after_arrivals.png / epic_after_soak_end.png. Close deferred to the epic land agent once the follow-ups on sase-142.4 are triaged.

## Dependencies

- **Depends on:** [sase-13i.1](sase-13i.1.md) ✓ · ⧖ 2026-09-19
- **Depends on:** [sase-13i.2](sase-13i.2.md) ✓ · ⧖ 2026-09-19
- **Depends on:** [sase-13i.3](sase-13i.3.md) ✓ · ⧖ 2026-09-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-13i.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-13i.4/README.md) | [sase-13i.4](sase-13i.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d949f06`](https://github.com/sase-org/sase/commit/d949f060ef74ebe8aa5cb3867640287737b159f4) | test(tui): guard session-sticky epic widget on empty apply | [sase-13i.4](sase-13i.4.md) | 2026-09-20 07:34:40 EDT |
