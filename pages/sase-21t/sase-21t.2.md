# Bead: sase-21t.2 — Make the scheduled Full CI visual-test job green

[Bead Pages](../README.md) / [sase-21t](README.md) / sase-21t.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pc--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pc.md) · **Assignee:** `sase-21t.2` · **Size:** medium
**Created:** 2026-12-20 16:49:50 EST · **Closed:** 2026-12-20 22:19:26 EST
**Plan:** [202612/repair\_master\_ci\_and\_answer\_qualification\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_master_ci_and_answer_qualification_gate.md)

## Description

visual-repair: start from the landed gate fixes, fix the two updates-indicator PNG tests that time out (restart-pending, stopwatch-overtime) and refresh every intentionally drifted ACE/pager PNG golden with just fix-tui-screenshots, inspecting each creation and update group before committing, so Full CI visual-test passes.

## Notes

[2026-12-20T22:59:33Z · sase-21t.2] On gate-fixes ad4fc94acb, reproduced six failures out of 13 indicator PNG tests in UTC, including the two 15s timeouts. Fixed only the test expectations and clock sequence. All 50 widget tests passed. Reviewed targeted screenshot run 76ac5b419e764c31be0f3e86c58d9165 against 60403aa4b1 (history-based ETA). Both updating badges add 0:07 only on the top bar. The three creations show 0:10 / ~7m, partial fill at 2:48 and solid overtime at 8:20. The amber restart-pending golden stays unchanged. Both local and TZ=UTC check-only captures (8e84f7ee5ada4fca8488e7568902148a and 646bc3db03aa4faca2c81e0e5bd64b1a) matched all 13 with zero unstable or skipped.

[2026-12-21T03:18:16Z · sase-21t.2] Redo on faf20ae2fa: the prior run's sase_10 edits were lost (only 3 untracked PNGs remained) and its staged monitor a7zmcj never launched. Indicator tests: restart predicate is "updates:  ⚙  ⬆ 3 " plus gear_state=="restart_pending"; overtime loads at clock 1100, waits for "/ ~7m", then advances to 1500 and calls _on_stopwatch_tick (widget unchanged, tests/test_updates_indicator.py 50/50). Full update run 7fab1cd3d5ed4930979b51806ea92b2b: created=3 updated=68 unchanged=1142, status applied, no skips. Landing 69 PNGs (3 creations byte-identical to the prior run's reviewed captures, 66 updates); 2 updates rejected (next note). Attribution uses first-drift windows from Full CI visual-test logs since the last green run 45939036724 (25bfca11d0). 9e752ed1b6: notification_* x14 + tool_runs_notification (NotificationModal highlight only), artifacts_plans_* x6 + files_nested_strip, artifacts_beads_* x4, artifacts_split_selected_* x4 (purple list highlights plus intended under-80-cell age/waves shedding pinned by tests/ace/tui/test_legend_tui_panes.py). a2bf0a67d0: models_panel_* x4 + prompt_model_* x4 (gpt-5.6-sol to gpt-6.2-sol fixture). 7ca81b8ef6: question_copy_panel_* x2. 35f1bcbb95: snippet_save_confirm_diff (stored global scope kept). 60403aa4b1: updates_indicator_updating* x2 (0:07) plus 3 stopwatch creations. 9a56a1fe21: agents_jump_panel_* x6 (new "l first running member" chip reflows footer). c14bbd51a8: agents_deck_* x7 (reply cards land at bottom). 91865a9da9/c1205dd801/4653a6811f: agents_runner_slot_waits* x2, agents_waiting_session_child (named wait targets widen list, WAITED ON BY roster). dc4887d32f: agents_tribe_panel_prompts_* x2 (fallback plan root without a concrete main step rolls up RUNNING, per plan refused_monitor_plan_root_landing). 458090dfcd: agents_archive_help (added help rows move the ctrl+d page where the test stops at the Archive title). b4fe4a28b5: agents_fleet_remote_tribe_sessions, agents_session_panel_turns_gate, agents_weighted_runner_capacity_120x40 (PENDING GATE callout). 981597b3f1: agents_retry_e2e_plan_session_countdown (immediate summary shows SKILLS/WORKSPACES resolving rows because the test disables enrichment; identical in every CI run that reached capture).

[2026-12-21T03:18:28Z · sase-21t.2] Rejected 2 updates. (1) agents_named_proc_detail was a regression: 981597b3f1 switched paints to immediate_detail_header_summary, which is never None, but named procs never start header enrichment, so 6 SASE CONTEXT lanes stayed "resolving…" (probe: unchanged after 10s). Fixed with paint_detail_header_summary (cached-only summary for named procs) at both paint sites, plus a unit test in tests/ace/tui/test_fast_enrichment_phase1.py. That golden now matches HEAD unchanged. (2) agents_waiting_bare_prompt_inlay_200x40 captured an expanded AGENT TURN header only in the local parallel run. It matches HEAD alone and in all 53 CI runs, so HEAD was kept. Verification: just test-visual (full, check-only) exit 0, clean, unchanged=1210, run 61b0f0c436d549c9834fdbb03d40e802. Three untouched nodes matched only on recapture: bare_wait inlay and agents_final_rows 60/80. TZ=UTC targeted check (indicator, named procs, retry e2e) clean, 20 unchanged, 0 unstable. 33 CI first-attempt actual.png files from run 50695724773 are pixel-identical to the new goldens. TUI import footprint 11,846,977 is under the cap. just fix is clean. sase tool run check f12ca2bbf0adebaf36004f427c809680 passed (symvision needed sase repo open sase-bob to refresh stale external refs). All 8 sase-20k goldens are now current.

[2026-12-21T03:18:43Z · sase-21t.2] PROPOSED FOLLOW-UP: close sase-20k — all 8 models_panel/prompt_model goldens refreshed (a2bf0a67d0 fixture rename) and check-clean in the sase-21t.2 commit.

[2026-12-21T03:18:49Z · sase-21t.2] PROPOSED FOLLOW-UP: close sase-1ye — all 20 Agents-tab/question-panel goldens it lists are attributed (9a56a1fe21, c14bbd51a8, Dec 7 wait-target commits, dc4887d32f, 7ca81b8ef6; see sase-21t.2 attribution note) and refreshed in the sase-21t.2 commit.

[2026-12-21T03:18:55Z · sase-21t.2] PROPOSED FOLLOW-UP: fix the keybinding-footer Ctrl+J/Ctrl+K "jump" vs "cards" race (deck_cards_spread) that still threatens Full CI visual-test — CI renders the stale "cards" label in agents_weighted_runner_capacity_expanded_80x32 (8/53 scheduled runs, always 14077px) and agents_final_rows_60x40/80x40 (7/53, tracked by sase-1nx); one of the two hit every one of the last 7 scheduled runs, never reproduces locally, so reply-gate may see a red visual-test after this refresh and may need its one allowed failed-jobs rerun.

[2026-12-21T03:19:01Z · sase-21t.2] PROPOSED FOLLOW-UP: agents_waiting_bare_prompt_inlay_200x40 renders the AGENT TURN header expanded ("▲ d less") in the local full parallel visual run but collapsed alone and in CI — an order-dependent header-expansion leak between tests on one xdist worker; check passes only via serial recapture.

[2026-12-21T03:19:07Z · sase-21t.2] PROPOSED FOLLOW-UP: pending-gate callout (b4fe4a28b5, _agent_pending_gate.py:103 gate_label or gate_kind or gate_id) shows a raw composite gate_id ("v1|origin:77:sase_inst_v1_…|project:9:…") for label-less remote gates, visible in the agents_fleet_remote_tribe_sessions golden — prefer a humanized fallback such as the gate agent name.

[2026-12-21T03:19:13Z · sase-21t.2] PROPOSED FOLLOW-UP: test_real_loader_plan_agent_session_retry_countdown_png_snapshot patches header enrichment off, so since 981597b3f1 its golden bakes in frozen "SKILLS/WORKSPACES · resolving…" rows; pin a resolved summary instead. The same test also timed out once in CI (run 50625022743) waiting for the Main deck to select Reply.

[2026-12-21T03:19:26Z · sase-21t.2] Full CI visual-test repair verified: 2 indicator timeouts fixed in tests, 3 creations + 66 attributed updates, named-proc SASE CONTEXT regression fixed in code (golden unchanged), order-dependent bare-wait inlay kept at HEAD. just test-visual full check exit 0 (1210 unchanged), TZ=UTC targeted check clean, 33 CI actuals pixel-match, sase tool run check f12ca2bbf0adebaf36004f427c809680 passed, no epic symbols. Residual CI risk: footer jump/cards flake (PROPOSED FOLLOW-UP).

## Dependencies

- **Depends on:** [sase-21t.1](sase-21t.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21t.3](sase-21t.3.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21t.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.2/README.md) | [sase-21t.2](sase-21t.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ff4ca2e`](https://github.com/sase-org/sase/commit/ff4ca2e262da8603fb1d517b008c7b9d28da9830) | fix(tui): repair Full CI visual-test and keep named procs off pending SASE CONTEXT lanes | [sase-21t.2](sase-21t.2.md) | 2026-12-20 22:20:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21t.2][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.2/README.md

<!-- sase:referenced-by:end -->
