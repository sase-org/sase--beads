# Bead: sase-j7 — Fix the sase-ct flake class at its root - process-global state leaking between tests

[Bead Pages](../README.md) / sase-j7

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-j0.w1.f0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-j0.w1.f0/README.md) · **Assignee:** `sase-j7.land`
**Created:** 2026-08-10 15:44:26 EDT
**Plan:** [202608/fix\_sase\_ct\_flake\_class.md](https://github.com/sase-org/sase--plans/blob/main/202608/fix_sase_ct_flake_class.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/fix_sase_ct_flake_class.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-13c][2] | AcePage reset-hook leak assertion is in the process-global/harness-leak neighborhood that sase-j7 owns; filed as a node-specific flake because j7 phases are closed and this is not the sase-ct umbrella. |
| related | [bead:sase-1fy][3] | Open flake-class epic for parallel-lane failures; this node is not named there and is not confirmed to be process-global state |
| related | [bead:sase-1g5][4] | Open parallel-lane flake-class epic; this node is not named there and is not confirmed to be process-global state |
| related | [bead:sase-1gg][5] | Parallel-lane flake class epic. This node is a Textual compose race, not a confirmed process-global leak; sase-j7 note #85 already records it |
| related | [bead:sase-1gh][6] | sase-j7 note #86 records this full-lane/pass-isolation observation; not confirmed process-global |
| related | [bead:sase-1gi][7] | sase-j7 note #86 records this full-lane/pass-isolation observation; not confirmed process-global |
| related | [bead:sase-1kf][8] | Active epic fixing process-global state leaking between tests; this flake is a leaked module-attribute override between tests |
| related | [bead:sase-1lq][9] | sase-j7 targets process-global state leaking between tests; a leaked cwd is in that class and its leak detector may be extended to catch it |
| related | [bead:sase-1nr][10] | Shared-state leak tooling may help isolate this broad-suite descriptor-order failure; causal mechanism is not yet proven |
| related | [bead:sase-1on][11] | Global-state leak investigation may explain extra indexed agents, but the causal mechanism is not proven |
| related | [bead:sase-1oo][12] | Shared prepass/index isolation investigation may benefit from the leak detector; no confirmed causal ownership |
| related | [bead:sase-1q8][13] | Active epic fixing the full-lane process-global flake class; these nodes may share it |
| related | [bead:sase-1qu][14] | Adjacent process-global test-state class; this is a hidden warm-cache dependency rather than a leak |
| related | [bead:sase-1u4][15] | Process-global test-leak epic whose notes #91/#93 already recorded this exact git_lock_facade capture mechanism without an owner |
| related | [bead:sase-1vg][16] | Process-global state leaking between tests is sase-j7's domain |
| related | [bead:sase-me][17] | active flake-retirement epic with prior notification-store pass-isolation evidence and baseline-shrink ownership. This task remains node-specific because the current evidence does not prove the same process-global state leak root cause;... |
| related | [bead:sase-mv][18] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests', all five phases closed and awaiting its land agent. This node is the same class (process-global config cache, green in isolation and... |
| related | [bead:sase-n5][19] | in-progress epic fixing the sase-ct flake class at its root (process-global state leaking between tests). This node is the same class; sase-j7.2's leak detector is the natural instrument if host config/launch-setting rows are shifting re... |
| related | [bead:sase-nf][20] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. If this node's trigger turns out to be a poisoning test rather than a race in the blocked-read path, sase-j7.2's global-state leak d... |
| related | [bead:sase-nj][21] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. This is a fresh instance of exactly that class (a process-global monkeypatch on sase.procs.store._call_binding catching another test... |
| related | [bead:sase-nl][22] | in-progress epic owning the 'process-global state leaking between tests' flake class at its root; this node is a member of that class but was not in sase-j7's inventory. |
| related | [bead:sase-nz][23] | in-progress epic owning process-global state leaking between tests. If the root cause here turns out to be a leaked global (approval lock, agent-name registry, or workspace claim), that epic's leak detector from phase sase-j7.2 is the ri... |
| related | [bead:sase-o0][24] | in-progress epic whose phase sase-j7.5 owned 'shrinking the baseline'. All five of its phases are closed and it is awaiting its land agent. Not routed there because sase-j7's scope is process-global state leaking between tests, and the m... |
| related | [bead:sase-o1][25] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. Same class, but that epic's five phases are all closed and it is waiting on its land agent, and this node's defect is in the test's... |
| related | [bead:sase-o5][26] | in-progress epic owning process-global state leaking between tests. Adjacent but not the same mechanism: this is fork-after-threads inheritance, not a leaked module global. That epic's leak detector (tests/_global_state_leak_detector.py)... |
| related | [bead:sase-oe][27] | in-progress epic fixing the sase-ct flake class at its root (process-global state leaking between tests). Not a duplicate and not the cause: check whether its root-cause work already covers this node's mechanism before writing a node-loc... |
| related | [bead:sase-oh][28] | in-progress process-global leak epic. This node is ACE ConfirmActionModal wait_for timing until a traceback says otherwise; do not treat it as a config-cache leak without evidence. |
| related | [bead:sase-or][29] | in-progress epic owning process-global state leaking between tests. Adjacent but not the same mechanism: this is fork-after-threads inheritance, not a leaked module global. That epic's leak detector (tests/_global_state_leak_detector.py)... |
| related | [bead:sase-oz][30] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. It owns the mechanism work and the leak-detector gate for this class, and its acceptance includes 'the tests behind sase-ct stop fai... |
| related | [bead:sase-p9][31] | in-progress epic for the flake class rooted in process-global state leaking between tests. Recording the boundary explicitly: this node is NOT in that class. It builds its own ZDOTDIR, HOME, fpath, and zcompdump under tmp_path and shares... |
| related | [bead:sase-pg][32] | in-progress epic 'Fix the sase-ct flake class at its root'. That epic targets process-global state leaking between tests; this node's mechanism is different (a wall-clock budget measuring host contention), so it likely needs its own fix... |
| related | [bead:sase-q8][33] | in-progress epic fixing the flake class rooted in process-global state leaking between tests. This node fails only under parallel contention, so if the cause turns out to be shared state rather than wall-clock undo coalescing, it belongs... |
| related | [bead:sase-qr][34] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. Its scope covers this failure shape, but all five of its phases are closed and it is awaiting its land agent, so this was filed as a... |
| related | [bead:sase-qs][35] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. This is an instance of that class with a two-file deterministic repro; its leak detector work is the most likely place a fix belongs. |
| related | [bead:sase-sw][36] | Broad full-lane/pass-isolation flake cleanup may bear on this node, but the single observation does not prove the same root cause. |
| related | [bead:sase-t6][37] | Global-state leaking between tests is sase-j7's root-cause domain, and this node is that epic's own leak detector; the single observation does not prove the same root cause |
| related | [bead:sase-u0][38] | A 0.01s node that only fails under the parallel lane points at shared process-global parser/subcommand registry state, which is the leak class this epic is chartered to fix at its root. |
| related | [bead:sase-u1][39] | Config-schema comparison passes serially and fails only in the parallel lane, including on a clean tree - same process-global leak class this epic targets. |
| related | [bead:sase-u2][40] | in-progress epic fixing the process-global state leak class that produces this failure shape; check it before treating this node as an isolated defect |
| related | [bead:sase-uf][41] | A pure synchronous keymap-registry assertion with nothing local to race, so it likely belongs to the process-global-state leak class this epic fixes by mechanism; check its leak detector covers the keymap registry first. |
| related | [bead:sase-vm][42] | In-progress epic fixing the sase-ct flake class at its root. If this node's warm-cache precondition is lost because another test poisons global artifact-cache state, sase-j7.2's leak detector is the instrument. |
| related | [bead:sase-wv][43] | in-progress epic fixing the sase-ct flake class at its root (process-global state leaking between tests); this prompt-panel node may be another instance of that class |
| related | [bead:sase-x1][44] | in-progress epic fixing the process-global state leak class that produces this failure shape; check it before treating this node as an isolated defect |
| related | [bead:sase-x2][45] | in-progress epic fixing the process-global state leak class that produces this failure shape; check it before treating this node as an isolated defect |
| related | [bead:sase-xa][46] | in-progress epic fixing the sase-ct flake class at its root (process-global state leaking between tests); this prompt-panel node may be another instance of that class |
| related | [bead:sase-y7][47] | sase-j7 owns the process-global/persisted-state flake class this full-parallel-lane-only node most resembles |
| related | [bead:sase-yp][48] | sase-y5.land judged this node to match the full-lane-fail/isolation-pass class sase-j7 root-caused as process-global state leaking between tests |
| related | [bead:sase-yq][49] | matches the full-lane-fail/isolation-pass class this epic root-caused; its leak detector may localize this node |
| related | file:explicit:b5e36a4c8108159a2d2d821e | New prompt-bar test node repeats the missing text-area gutter component failure in the parallel lane; root cause remains unconfirmed |

_Plus 14 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/fix_sase_ct_flake_class.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13c/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fy/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g5/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gg/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gh/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gi/README.md
[8]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kf/README.md
[9]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1lq/README.md
[10]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nr/README.md
[11]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1on/README.md
[12]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1oo/README.md
[13]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1q8/README.md
[14]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qu/README.md
[15]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u4/README.md
[16]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vg/README.md
[17]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-me/README.md
[18]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mv/README.md
[19]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n5/README.md
[20]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nf/README.md
[21]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nj/README.md
[22]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nl/README.md
[23]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nz/README.md
[24]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o0/README.md
[25]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o1/README.md
[26]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o5/README.md
[27]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oe/README.md
[28]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oh/README.md
[29]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-or/README.md
[30]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oz/README.md
[31]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-p9/README.md
[32]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pg/README.md
[33]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q8/README.md
[34]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qr/README.md
[35]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qs/README.md
[36]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sw/README.md
[37]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-t6/README.md
[38]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-u0/README.md
[39]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-u1/README.md
[40]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-u2/README.md
[41]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-uf/README.md
[42]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vm/README.md
[43]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wv/README.md
[44]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x1/README.md
[45]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x2/README.md
[46]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xa/README.md
[47]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-y7/README.md
[48]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yp/README.md
[49]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yq/README.md

<!-- sase:links:end -->

## Description

The tests behind sase-ct stop failing under the full parallel lane because the process-global state that leaks between tests is fixed by mechanism, a leak detector gate makes the class non-recurring, tests/reproducible_flake_baseline.txt shrinks to only nodes proven still broken, and sase-ct, sase-iy.5, sase-j4, sase-j5, and sase-j6 are closed on evidence.

## Notes

[2026-08-10T23:29:55Z · sase-j7.4] DISCOVERED ISSUE: During fix_global_state_leaks verification on 2026-08-10, just check escalated to the full scoped pytest lane and failed exactly tests/notification_store/test_snooze_e2e_matrix.py::TestSnoozeStateMatrix::test_resnooze_replaces_the_single_scheduled_deadline after the ordinary lint gates passed. The same node passed immediately in isolation with .venv/bin/python -m pytest tests/notification_store/test_snooze_e2e_matrix.py::TestSnoozeStateMatrix::test_resnooze_replaces_the_single_scheduled_deadline -vv, and the full tests/notification_store/test_snooze_e2e_matrix.py file passed right after. A 14-worker tools/run_pytest cost pass on the same tree passed all 28,625 tests plus the new global-state detector with 0 poisoning changes, so this looks like a remaining full-lane/pass-isolation flake for the active sase-j7/sase-ct retirement work rather than a deterministic notification snooze contract break. Related but not duplicate: closed task sase-d7 covered an old core floor for notification snooze contracts; closed task sase-i5 covered expired bead snooze fixture dates.

[2026-08-11T00:15:36Z · sase-j9.land] DISCOVERED ISSUE: Follow-up proposals from phase sase-j9.1 independently recur during sase-j9 landing at HEAD c0238421b: just selection-health --fail-on-new-flake still names tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes and tests/test_bead/test_plus_one_presentation.py::test_post_close_plus_one_badge_marker_search_and_json_agree after both pass in isolated pytest runs. Corroborated exact ready tasks sase-jb and sase-j6; this evidence belongs to active epic sase-j7 because phase sase-j7.5 explicitly owns shrinking the flake baseline and closing those nodes.

[2026-08-11T10:19:25Z · xr] AUDIT (owner-directed review of open epics with no open child phases, 2026-08-11): reviewed and intentionally LEFT OPEN. All 5 phases are closed, but sase-j7.5's own close note states plainly: 'Did not close sase-j6, sase-ct, or sase-iy.5 because the explicit retire criteria are not met.' Of the five beads this epic's description commits to closing, only sase-j4 and sase-j5 are closed; sase-ct and sase-j6 are still READY and sase-iy.5 is still in progress. Two PROPOSED FOLLOW-UPs from sase-j7.5 also remain untriaged (residual flake-baseline blockers sase-jb/sase-j6/sase-jf, and the failing test-cost budget gate). This epic still needs its land agent.

[2026-08-11T11:29:33Z · toobig-2e.split_file.src.sase.ace.tui.widgets.prompt_stack.0] DISCOVERED ISSUE: During unrelated prompt_stack module-splitting verification on 2026-08-11, just check escalated to the full 14-worker suite (28,781 items) and reached 99% before tests/test_axe_run_agent_helpers_questions.py::test_answer_keeps_question_marker_until_runner_slot_claim hung for more than 74 minutes. A py-spy stack sample showed that worker blocked in sase.notification_gates.poller.wait_for_gate at poller.py:134 via handle_questions_flow while every other xdist worker was idle. After interrupting the run, the exact node passed immediately in isolation: 1 passed in 5.10s, 1.15s call time. This is a fresh full-parallel/pass-isolation notification-gate state leak consistent with sase-j7's explicit root-cause scope; routed here via /sase_new_task rather than creating a standalone task.

[2026-08-11T19:02:10Z · y3] DISCOVERED ISSUE: During fix_ci_model_alias_availability verification on 2026-08-11, just check-full passed the full pytest cost lane but failed only the final flake-baseline selection-health gate. Baseline-exceeding nodes were the five test_core_vcs_log.py classify_origin/parse nodes already tracked by task sase-jq and tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection tracked by task sase-iu. The local patch only touches tests/test_bead/test_work_rendering_models.py, so this is unrelated to the model-alias availability isolation fix.

[2026-08-11T21:40:04Z · sase-js.5] DISCOVERED ISSUE: During file_ref_and_object_store (sase-js.5) verification on 2026-08-11, just check-full passed lint, SASE validation, committed-plan validation, and the full pytest cost lane, then failed only the flake-baseline selection-health gate. Baseline-exceeding nodes were the five test_core_vcs_log.py classify_origin/parse nodes tracked by task sase-jq and tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection tracked by task sase-iu. The local diff is artifact refs/@file/object-store work and does not touch VCS-log parsing or contract manifest selection. Corroborated on both tasks; no new task bead created.

[2026-08-12T01:51:57Z · ci_fix.sase.y] DISCOVERED ISSUE: On 2026-08-12, default-branch CI repair verification at pinned master 62951abcb4a20d3c7ad5c01190433ee91f837f9c independently reproduced tests/ace/tui/test_logs_pane.py::test_logs_tab_g_and_shift_g_scroll_detail_extremes as the only just check-full failure after 29,002 passes; it then passed 31/31 isolated reruns. Corroborated exact task sase-jb.

[2026-08-12T12:57:35Z · sase-js.6] DISCOVERED ISSUE: During reference-links/referenced-by implementation verification on 2026-08-12, just check-full passed every lint/SASE/committed-plan gate and the full pytest cost lane, then failed only selection-health --fail-on-new-flake. The current baseline-exceeding nodes are the five test_core_vcs_log.py classify_origin/parse nodes tracked by ready task sase-jq plus tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection routed to sase-iu. Current implementation touches prompt artifact reference-link publication and Referenced By write-back, not VCS-log parsing or contract-manifest selection. Corroborated on sase-jq; no new task bead created.

[2026-08-12T15:41:48Z · yj] DISCOVERED ISSUE: During bead_list_summary_line verification on 2026-08-12, just check-full passed formatting, every lint gate, SASE validation, committed-plan validation, and the full pytest cost lane, then failed only the flake-baseline selection-health gate. Baseline-exceeding nodes were the five test_core_vcs_log.py classify_origin/parse nodes tracked by task sase-jq plus tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection tracked by task sase-iu. Current diff touches bead list summary presentation/CLI/docs/tests and golden fixtures, not VCS-log parsing or contract-manifest selection. Corroborated on both tasks; no new task bead created.

[2026-08-12T18:36:57Z · sase-k0.4.land] DISCOVERED ISSUE: Phase sase-k0.4.2 independently hit the post-test flake-baseline gate at HEAD 9960d7444 after the full pytest lane passed. Five test_core_vcs_log.py nodes are exact duplicate task sase-jq; test_creation_budget_defers_then_converges_next_pass is exact duplicate task sase-kd; both received +1 evidence. test_contract_manifest_matches_marker_selection passed in isolation and closed sase-iu explicitly classifies later gate mentions as durable-record bookkeeping rather than a live manifest mismatch, so it was not reopened. No new task created. The phase's suggested cross-workspace-store scoping was declined: tests/_test_selection_health_store.py deliberately shares the host-local project store across numbered workspaces and records workspace/change-set identity; the actionable outcomes are the already-filed node-specific flakes/classifier work, which this epic's flake retirement scope bears on.

[2026-08-12T19:13:17Z · sase-k3.land] DISCOVERED ISSUE: tests/test_multi_prompt_launcher_xprompt_groups.py::test_launcher_qualifies_research_swarm_per_dispatch is an order-dependent full-lane flake, reported independently by two epic sase-k3 phase agents and routed here by sase-k3.land rather than to retired umbrella sase-ct (its close reason forbids +1 and directs narrow records; this node's failure mode -- passes in isolation, fails under the parallel lane, 'likely shared/global state leaking across test modules' per the reporter -- is exactly this epic's process-global-state-leak scope, and phase sase-j7.5 owns shrinking tests/reproducible_flake_baseline.txt, which does not currently list this node).

EVIDENCE: sase-k3.1 (2026-08-12T16:44:48Z) -- passes standalone and in its own file every time, intermittently fails as part of the full just test-scoped suite. sase-k3.5 (2026-08-12T17:31:11Z) -- failed in the just test-scoped parallel (-n) run, passed cleanly in isolation; attributed to xdist worksteal ordering, unrelated to that phase's ace/patch/axe changes. Prior recurrence: closed task sase-hj's two close notes (2026-08-08) call this exact node a 'tracked flake' seen twice under just check's escalated full suite, each time passing immediately in isolation, and recorded it on sase-ct and sase-h8.10.5.

NOT REPRODUCED SINCE: sase-k3.6's just check-full at 1f388edee did not name this node (its flake-gate failures were the five sase-jq test_core_vcs_log nodes, sase-kd, and sase-iu), and sase-k3.land's just check at 67d846327 escalated to the full suite (rule: core-identity-changed) and passed with this node green. So the four observations span 2026-08-08 to 2026-08-12 with no live reproduction in the two most recent full lanes -- intermittent, not currently deterministic. RELATED: sase-ct (retired umbrella, do not +1), sase-hj (closed, first recorded this node).

[2026-08-12T19:37:38Z · sase-jx.5.5.land] DISCOVERED ISSUE: Phase sase-jx.5.5.2 proposed the flake-baseline overflow seen while closing finish_jx5_landing: tools/selection_health --fail-on-new-flake at b4c6038e6 reported seven nodes over tests/reproducible_flake_baseline.txt after just check-full passed the full non-visual test-cost lane. Exact duplicate tasks received +1 evidence: sase-jq for the test_contract_manifest/test_core_vcs_log set and sase-kd for test_external_mirror_issues.py::test_creation_budget_defers_then_converges_next_pass. The AXE chop-overrun landing diff does not touch those areas; no new task bead created.

[2026-08-12T20:52:03Z ·

… and 82617 more characters

## References

- file:explicit:5bc92da2e11b343f55822d95

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-j7.1](sase-j7.1.md) | Fix the confirmed xprompt VCS-tag cache leak | ✓ closed | medium | 2026-08-10 | 1 | 1 |
| [sase-j7.2](sase-j7.2.md) | Build a global-state leak detector and inventory every leak in the suite | ✓ closed | medium | 2026-08-10 | 1 | 1 |
| [sase-j7.3](sase-j7.3.md) | Stop the flake gate from flagging node IDs that no longer exist | ✓ closed | medium | 2026-08-10 | 1 | 1 |
| [sase-j7.4](sase-j7.4.md) | Fix every inventoried leak and root-cause the residual flakes | ✓ closed | large | 2026-08-10 | 1 | 1 |
| [sase-j7.5](sase-j7.5.md) | Shrink the baseline, run the exit criteria, and close the beads | ✓ closed | medium | 2026-08-10 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-j7: Fix the sase-ct flake class at its root - process-global state leaking between tests [in_progress]"]
    n1["sase-j7.1: Fix the confirmed xprompt VCS-tag cache leak [closed]"]
    n2["sase-j7.2: Build a global-state leak detector and inventory every leak in the suite [closed]"]
    n3["sase-j7.3: Stop the flake gate from flagging node IDs that no longer exist [closed]"]
    n4["sase-j7.4: Fix every inventoried leak and root-cause the residual flakes [closed]"]
    n5["sase-j7.5: Shrink the baseline, run the exit criteria, and close the beads [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n4
    n1 -.-> n5
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-j7.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-j7.1/README.md) | [sase-j7.1](sase-j7.1.md) | 1 |
| [bbugyi200.athena.sase-j7.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-j7.2/README.md) | [sase-j7.2](sase-j7.2.md) | 1 |
| [bbugyi200.athena.sase-j7.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-j7.3/README.md) | [sase-j7.3](sase-j7.3.md) | 1 |
| [bbugyi200.athena.sase-j7.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-j7.4.md) | [sase-j7.4](sase-j7.4.md) | 1 |
| [bbugyi200.athena.sase-j7.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-j7.5/README.md) | [sase-j7.5](sase-j7.5.md) | 1 |
| [bbugyi200.athena.sase-j7.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-j7.land/README.md) | [sase-j7](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1b47ea7`](https://github.com/sase-org/sase/commit/1b47ea712ad1e75cbde27ea6aacb32b39daa429c) | feat(selection-health): skip stale node IDs in the reproducible-flake gate | [sase-j7.3](sase-j7.3.md) | 2026-08-10 16:17:14 EDT |
| sase | [`c052094`](https://github.com/sase-org/sase/commit/c0520947de793ff7c10422d4cf18fef19f81f5b4) | fix(cache): give workspace-provider metadata caches a real invalidation entry point | [sase-j7.1](sase-j7.1.md) | 2026-08-10 16:24:22 EDT |
| sase | [`6f4a032`](https://github.com/sase-org/sase/commit/6f4a032cd4ae8ffccd3d9707af2b8537d967b6fc) | test: add opt-in global state leak detector | [sase-j7.2](sase-j7.2.md) | 2026-08-10 17:25:21 EDT |
| sase | [`6385a8e`](https://github.com/sase-org/sase/commit/6385a8ebb16d6315b2fd74fd4ef47b630f516ace) | test: gate cost lane on global-state leak detector | [sase-j7.4](sase-j7.4.md) | 2026-08-10 20:14:05 EDT |
| sase | [`b4d0045`](https://github.com/sase-org/sase/commit/b4d004522cd3ac502fa1e1ecdbff9a22afe94470) | test: shrink reproducible flake baseline | [sase-j7.5](sase-j7.5.md) | 2026-08-10 21:13:50 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1k3--code][1] | Check whether this process-global test flake belongs to the active leak epic | 1 |
| read-by | [agent:research.3a.grk][2] | Need live epic scopes and high-impact candidate task details to rank work without colliding with in-flight epics | 2 |
| read-by | [agent:research.3y.grk][3] | Need related epic/task context to judge impact of recently active task beads | 1 |
| read-by | [agent:sase-1eq.5.1.3--4][4] | Need class epic for process-global TUI flake leaks as citation for follow-up | 1 |
| read-by | [agent:sase-1gt.land][5] | Check causal ownership of reported TUI focus-isolation and RSS sampling failures | 1 |
| read-by | [agent:sase-1q5.6][6] | Cite the existing monitor-start flake evidence accurately | 3 |
| read-by | [agent:sase-1r8.land][7] | Locate the routed drain-accounting test-order DISCOVERED ISSUE note for sase-1r8.5 follow-up triage | 2 |
| read-by | [agent:sase-1rq.2.1.5.1.land][8] | Check causal ownership of global visual cache leaks | 1 |
| read-by | [agent:sase-1s7.5--2][9] | Need whether global leak detector owner covers the test-cost poisonings | 1 |
| read-by | [agent:sase-1s7.5--3][9] | Need whether global leak epic is live-owned before fixing token-refresh poisonings | 1 |
| read-by | [agent:sase-1sb.2.1.land--3][10] | Determine whether the models-panel snapshot-worker race has an in-progress fix that should receive this evidence. | 1 |
| read-by | [agent:sase-1vb.3][11] | Check the existing global-state leak root-cause epic before implementing this phase's fixes | 1 |
| read-by | [agent:sase-1vb.land][12] | Check whether the leak epic owns intermittent refresh-thread poisoning from deck pilot tests | 2 |
| read-by | [agent:toobig-am.archive_controller_build.0][13] | Need to determine whether this parallel-only Archive focus test failure is within the active process-global state flake epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1k3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.5.1.3.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1gt.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1q5.6/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r8.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.2.1.5.1.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1s7.5.md
[10]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.2.1.land.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.3/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.land/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-am.archive_controller_build.0/README.md

<!-- sase:referenced-by:end -->
