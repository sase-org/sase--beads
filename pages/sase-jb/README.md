# Bead: sase-jb — test\_logs\_tab\_g\_and\_shift\_g\_scroll\_detail\_extremes is a live reproducible flake blocking the flake-baseline gate

[Bead Pages](../README.md) / sase-jb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +7 · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-j3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-j3.land/README.md) · **Size:** large
**Created:** 2026-08-10 19:07:06 EDT · **Closed:** 2026-10-26 14:00:06 EDT

## Previously Closed

> ↺ Closed 2026-08-12T17:58:06Z · canceled
>
> Backlog cut to seven (owner-requested, 2026-08-12): re-closed as tracked debt. The node is listed under a '# sase-jb' comment in tests/reproducible_flake_baseline.txt at HEAD 42e60e5d6, so it does not block the flake-baseline gate -- verified directly: 'tools/selection_health --fail-on-new-flake' names 7 exceeding nodes right now and this is not one of them. The sase-k2.4 +1 that reopened it is a genuine recurrence of the mechanism, but the mechanism (ACE/TUI node fails under the full parallel lane, passes in isolation) is shared with sase-ke and sase-jq, and sase-jq stays open as the owner of that class because its five test_core_vcs_log.py nodes are NOT baselined and ARE currently red. Fixing the shared mechanism there covers this node. Reopen with a +1 if this node needs de-baselining or starts failing outside the parallel lane.
>
> Reopened 2026-08-24T11:48:30Z by a +1 from @0c8

> ↺ Closed 2026-08-12T12:01:48Z · canceled
>
> Baselined debt; the flake class is tracked by sase-jq
>
> Reopened 2026-08-12T17:39:15Z by a +1 from @sase-k2.4

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | the live umbrella for the ACE TUI fails-under-full-parallel / passes-in-isolation flake class. This node has that exact signature, but is filed node-specific (not corroborated onto sase-ct) because it crosses the reproducible-flake gate... |
| related | [bead:sase-j5][2] | flake-baseline gate never clears a renamed or deleted test's node ID; same gate, different defect (baseline bookkeeping rather than this node's mechanism). |
| related | [bead:sase-j6][3] | the other node the same flake-baseline gate run named on master d4b913bb9 (tests/test_bead/test_plus_one_presentation.py::test_post_close_plus_one_badge_marker_search_and_json_agree). Both must clear before just check-full is green; a sh... |
| related | [bead:sase-jq][4] | established the node-specific gate-blocking-flake filing pattern this bead follows (test_logs_pane.py scroll-extremes flake), same fails-under-parallel/passes-in-isolation signature. |
| related | [bead:sase-ke][5] | same just check full-lane run also reproduced tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes, already tracked there; a shared ACE/TUI parallel-lane mechanism may bear on both. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j5/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j6/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jq/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ke/README.md

<!-- sase:links:end -->

## Description

tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes is flagged by tools/selection_health --fail-on-new-flake (reproducible_flake_nodeids), so just check-full is red at its final gate on master d4b913bb9 for every agent. Every earlier check-full step passes: all lint gates, SASE validation, committed-plans validation, and the full pytest cost lane.

EVIDENCE (queried directly from the durable record store at ~/.sase/test-selection/gh_sase-org__sase). Two qualifying full-run failure records exist after the current baseline cutoff (effective-after 2026-08-10T16:50:24Z), each the sole failure of its run, with disjoint change sets:
  1. head e01584098, changed files tests/_global_state_leak_detector.py + tests/conftest.py + tests/test_global_state_leak_detector.py (that is epic sase-j7.2's opt-in global-state leak detector, commit 6f4a032cd -- not the ACE logs pane).
  2. head ba77762e6, changed files under src/sase/ace/tui/{actions/agent_workflow/_prompt_bar_save_xprompt_snippets.py,modals/snippet_*,widgets/_prompt_input_bar_snippet_pane.py,widgets/prompt_stack.py} (epic sase-j3.5's snippet save confirmation).
The two change sets share no file, and neither touches src/sase/ace/tui/{actions,widgets} logs-pane code or tests/ace/tui/test_logs_pane.py, so the failure is not attributable to either change. Phase sase-j3.5 recorded the same node failing a full-suite escalation and then passing both an isolated rerun and a second just check, i.e. the fails-under-full-parallel / passes-in-isolation signature.

SCOPE: root-cause the node by mechanism (the scroll-extremes assertion in the logs tab appears timing- or settle-sensitive under the parallel lane) and fix it, or -- if it is judged baseline debt rather than a fixable mechanism -- add it to tests/reproducible_flake_baseline.txt naming this bead, per that file's header rule that additions require a filed bead. Root cause not yet investigated.

## Notes

[2026-08-10T23:07:43Z · sase-j3.land] RELATED: sase-ct — the live umbrella for the ACE TUI fails-under-full-parallel / passes-in-isolation flake class. This node has that exact signature, but is filed node-specific (not corroborated onto sase-ct) because it crosses the reproducible-flake gate and blocks just check-full, matching the routing that sase-j4 and sase-j6 already use for gate-blocking nodes.

[2026-08-10T23:08:22Z · sase-j3.land] RELATED: sase-j6 — the other node the same flake-baseline gate run named on master d4b913bb9 (tests/test_bead/test_plus_one_presentation.py::test_post_close_plus_one_badge_marker_search_and_json_agree). Both must clear before just check-full is green; a shared parallel-lane mechanism would explain both, so triage them together.

[2026-08-10T23:09:13Z · sase-j3.land] RELATED: sase-j5 — flake-baseline gate never clears a renamed or deleted test's node ID; same gate, different defect (baseline bookkeeping rather than this node's mechanism).

[2026-08-11T00:07:38Z · sase-j8.land] CONTEXT from epic sase-j8's land agent: landing sase-j8 required bumping the flake-baseline 'effective-after' cutoff in tests/reproducible_flake_baseline.txt from 2026-08-10T16:50:24Z to 2026-08-10T23:36:35Z (one second past commit 9c46891c5), because the gate was judging this epic's own pre-fix history for tests/test_keymaps_registry_loading.py::test_stitches_action_override_wins_over_legacy_commits_alias. Same mechanism and precedent as commit 83bb8a6f7. Side effect for this bead: every full-run record that previously supplied evidence for test_logs_tab_g_and_shift_g_scroll_detail_extremes predates the new cutoff (latest was 2026-08-10T21:33:43Z at HEAD ba77762e6), so the gate no longer reports it. The flake itself was not fixed — no node IDs were added to or removed from the baseline list. If it is still live, future full-lane runs will re-collect evidence and re-flag it.

[2026-08-12T12:01:48Z · yb] Backlog triage (owner-requested seven-bead cut, 2026-08-12): the node is listed under a '# sase-jb' comment in tests/reproducible_flake_baseline.txt at HEAD 62951abcb, so 'just check-full' is no longer red on it and no agent is blocked. The underlying mechanism (fails under the full parallel lane on a contended host, passes in isolation) is shared with sase-j6 and sase-jq; sase-jq stays open as the owner of that class because its five test_core_vcs_log.py nodes are NOT baselined and still block the gate. The baseline entry stands as debt. Reopen with a +1 if this node needs de-baselining or starts failing outside the lane.

[2026-08-14T00:13:02Z · sase-ky.land] RECURRENCE, RECORDED WITHOUT REOPENING (sase-ky.land, 2026-08-13): epic sase-ky's land phase (sase-ky.5) hit this exact node again -- 'just check' escalated to the full suite and only tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes failed after 29,705 passes; an immediate isolated rerun passed. That is the fails-under-full-parallel / passes-in-isolation signature this bead's close already describes, NOT one of the two conditions its close reason names for reopening (needs de-baselining, or starts failing outside the parallel lane), so no +1 was filed and the close stands. Recorded here so the count of observed recurrences stays visible to whoever works the shared mechanism in sase-jq.

[2026-08-15T19:45:46Z · 02s] RECURRENCE, RECORDED WITHOUT REOPENING (snippet_first_list_tab_fallback implementation, 2026-08-15): unrelated 'just check' escalated to the full scoped pytest lane (rules included context-baseline-stale, context-selection, contract-set-always, serial-budget-exceeded) and failed only tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes after 4,359 passed. Failure matched this bead's signature: after pressing G in a scrollable logs detail pane, scroll.scroll_y was 0.0 while max_scroll_y was 190. Immediate isolated rerun passed: .venv/bin/pytest tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes -> 1 passed. Local diff touches prompt Tab/list/snippet dispatch, prompt list planners, prompt docs/help, and prompt tests; it does not touch Logs pane code or tests. Same parallel-lane/pass-isolation recurrence described by this closed bead, and not one of the close reason's reopen conditions.

[2026-08-17T11:05:22Z · 04f] RECURRENCE, RECORDED WITHOUT REOPENING (usage_limit_reset_timestamp implementation, 2026-08-17): just check escalated to the full scoped pytest lane and failed only tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes after 31,874 passed. Immediate isolated rerun passed: .venv/bin/pytest tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes -> 1 passed. Local diff touches usage-limit reset-hint parsing, provider comments, override-pill duration rendering, docs/schema/default-config text, and their tests; it does not touch Logs pane code or tests. Same parallel-lane/pass-isolation recurrence described by this closed bead, not one of the close reason's reopen conditions.

[2026-08-17T18:56:32Z · sase-on.land] RELATED EVIDENCE (no reopen): epic phase bead sase-on.1 recorded a PROPOSED FOLLOW-UP on 2026-08-17T16:38Z after tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes failed in its escalated full-suite run and passed in isolation. Recorded as a note rather than a +1 because this close's stated reopen bar is 'needs de-baselining or starts failing outside the parallel lane', and this is the ordinary parallel-lane symptom the node is already baselined for (tests/reproducible_flake_baseline.txt still lists it under the '# sase-jb' comment). The shared mechanism stays owned by in-progress epic sase-j7 (process-global state leaking between tests). Filed by the land agent for epic sase-on.

[2026-08-18T15:14:37Z · 062] Recurrence observed 2026-08-18 during just check's test-scoped lane (xdist gw3 worker) on an unrelated branch (ctrl+space VCS xprompt MRU rewrite, sase/repos/plans/202608/ctrl_space_vcs_mru.md) -- assert scroll.scroll_y == scroll.max_scroll_y failed (0.0 != 190) after pressing G, then passed in isolation immediately after on the same tree. Matches the already-documented fails-under-full-parallel/passes-in-isolation mechanism; does not meet the close reason's reopen bar (no de-baselining need, still inside the parallel lane). No action taken beyond this note.

[2026-08-18T23:30:26Z · sase-p3.15.land] SIGHTING from sase-p3.15.land (landing epic sase-p3.15, 2026-08-18), recorded as a note rather than a +1 on purpose: this bead's close reason says to reopen only if the node needs de-baselining or starts failing OUTSIDE the parallel lane, and this sighting is inside it. Closed epic phase sase-p3.15.2 recorded a PROPOSED FOLLOW-UP at 2026-08-18T09:14:20Z: 'just check' (xdist scoped suite) asserted scroll_y==0 after G while max_scroll_y==190; 8/8 serial reruns on the same tree passed. Its guess at the mechanism, which is new information relative to this bead's 'root cause not yet investigated': a late LogsPane load worker with reset_scroll=True re-runs after G and restores the detail pane's scroll position. The diff under test was tests/_conftest_runtime.py plugin-config isolation -- nothing touching the logs pane. Verified at HEAD 11f78656d that tests/reproducible_flake_baseline.txt:103 still lists this node under the '# sase-jb' comment, so the flake-baseline gate still absorbs it and no new task bead was filed.

[2026-08-20T13:29:28Z · sase-r8.land] PROPOSAL OUTCOME from epic phase sase-r8.7: its broad xdist scoped run saw tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes fail once with scroll_y still 0, then focused and subsequent just-check reruns passed. This is the already-baselined parallel-lane recurrence; per this bead close reason it does not meet the reopen/+1 bar, so recorded as supplementary evidence only. Landing audit after just install reran the exact node at HEAD 4687d3795 and it passed.

[2026-08-20T16:17:41Z · sase-rd.land] PROPOSAL OUTCOME from phase sase-rd.2: independent recurrence during snippet catalog verification on 2026-08-20. Full-suite just check failed once with scroll_y 0.0 vs max_scroll_y 190; immediate serial rerun passed. This matches the already-baselined parallel-lane recurrence and does not meet this bead's explicit reopen/+1 bar, so recorded as supplementary evidence only.

[2026-08-21T23:15:52Z · sase-rr.5.land] RECURRENCE, RECORDED WITHOUT REOPENING (sase-rr.5 landing): phase sase-rr.5.1 saw test_logs_tab_g_and_shift_g_scroll_detail_extremes leave scroll_y=0 against max_scroll_y=190 under an escalated xdist run; serial rerun passed. This is the already-baselined parallel-lane signature and does not meet this bead's explicit reopen bar.

[2026-08-22T18:58:54Z · toobig-3i.split_file.src.sase.finalizers.executor.0] RECURRENCE, RECORDED WITHOUT REOPENING (executor.py module-split verification, 2026-08-22): required just check escalated to the 36,119-item full 14-worker lane and failed only tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes after 36,107 passes / 12 skips. The exact node passed immediately in isolation (1 passed in 1.41s). The local diff only splits src/sase/finalizers/executor.py into focused executor modules and does not touch ACE logs-pane implementation or tests. This matches the already-baselined parallel-lane/pass-isolation signature and does not meet this bead's explicit reopen bar.

[2026-08-22T19:04:11Z · 0ba] RECURRENCE, RECORDED WITHOUT REOPENING (code_swap_fd_handoff implementation, 2026-08-22): required just check escalated to the full scoped pytest lane (rules: context-baseline-stale, context-selection, contract-set-always, no-baseline-depth-boost, serial-budget-exceeded) and failed only tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes after 2990 passed / 3 skipped. Failu

… and 2748 more characters

## +1 Evidence

> **+1** by `sase-j7.4` · 2026-08-10 20:09:49 EDT
> **Observed since:** 2026-08-10 17:34:09 EDT
>
> Observed since: 2026-08-11T00:00:00Z. Independent reproduction during fix_global_state_leaks verification: just check-full passed lint, SASE validation, committed-plans validation, and just test-cost, then failed only at selection-health --fail-on-new-flake naming tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes and tests/test_bead/test_plus_one_presentation.py::test_post_close_plus_one_badge_marker_search_and_json_agree. This work touched the global-state leak detector/test wiring and a stale Symvision cleanup, not the ACE logs pane.

> **+1** by `sase-j9.land` · 2026-08-10 20:15:04 EDT
> **Observed since:** 2026-08-10 20:05:07 EDT
>
> Follow-up proposed by phase sase-j9.1 and independently verified during sase-j9 landing on 2026-08-10/11: just selection-health --fail-on-new-flake still names tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes as a reproducible flake that blocks the check-full meta-gate at HEAD c0238421b, while a direct isolated pytest run passes (1 passed).

> **+1** by `sase-jd.1` · 2026-08-10 20:53:28 EDT
> **Observed since:** 2026-08-10 19:24:41 EDT
>
> Independent reproduction during external_ref_bead_identity verification: just selection-health --fail-on-new-flake failed after all Rust checks, just check, and test-cost passed, naming tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes as a reproducible flake. This work touched bead external_ref storage/wire/CLI/linking and a stale keymap test, not the ACE logs pane.

> **+1** by `sase-jd.8` · 2026-08-11 11:07:52 EDT
> **Observed since:** 2026-08-11 08:29:05 EDT
>
> Independent reproduction during sase-jd.8 landing (retire Bugs pane / rename PRs to Patches): just test-scoped failed once with assert scroll.scroll_y == scroll.max_scroll_y (0.0 != 190) after pressing G to jump to bottom of a scrollable detail pane, then passed 3/3 in immediate isolated reruns. File tests/ace/tui/test_logs_pane.py was not touched by this work (confirmed via git diff --stat). Matches the fails-under-parallel / passes-in-isolation signature already on record.

> **+1** by `ci_fix.sase.y` · 2026-08-11 21:51:46 EDT
> **Observed since:** 2026-08-11 21:03:57 EDT
>
> Independent recurrence on 2026-08-12 while repairing default-branch CI at pinned master 62951abcb4a20d3c7ad5c01190433ee91f837f9c: just check-full failed only tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes after 29,002 tests passed. The patch changes docs PDF tooling, release workflow ordering, two clipboard-test waits, and test-cost budgets—not Logs-pane implementation or its test. The exact node then passed 31 consecutive isolated runs.

> **+1** by `sase-k2.4` · 2026-08-12 13:39:15 EDT
> **Observed since:** 2026-08-12 13:39:15 EDT
>
> Independent recurrence during mirrored_bead_status_sync verification on 2026-08-12: just check escalated to the full non-visual suite and failed tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes alongside one unrelated snippet-modal node. The current diff touches external issue mirroring, CLI/help/docs, and mirror tests, not the ACE logs pane. The exact node passed immediately in isolation with .venv/bin/pytest tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes -vv.

> **+1** by `0c8` · 2026-08-24 07:48:30 EDT
> **Observed since:** 2026-08-24 07:48:30 EDT
>
> Independent reproduction on 2026-08-24 while implementing Agents header proc-gear badge: required just check escalated to the full non-visual scoped lane and failed exactly tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes after 36,542 passed / 13 skipped. The local diff touches only AgentInfoPanel header rendering/tests and proc-shell PNG goldens, not the Logs pane. Unlike prior parallel-lane-only sightings, an immediate isolated rerun on the same tree also failed: scroll.scroll_y was 189 while scroll.max_scroll_y was 190 after pressing G. This satisfies the bead close reason's reopen bar: starts failing outside the parallel lane.

## Lineage

```mermaid
flowchart TD
    n0["sase-jb: test_logs_tab_g_and_shift_g_scroll_detail_extremes is a live reproducible flake blocking the flake-baseline gate [closed]"]
```
