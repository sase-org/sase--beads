# Bead: sase-j0 — just check-full is red on master: every suite-cost summary budget and two ACE/Textual cause budgets are exceeded

[Bead Pages](../README.md) / sase-j0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +38 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-il.7.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-il.7.land/README.md) · **Assignee:** `sase-j0` · **Size:** large
**Created:** 2026-08-10 13:48:22 EDT · **Closed:** 2026-11-28 02:38:37 EST

## Previously Closed

> ↺ Closed 2026-08-10T18:58:04Z · done
>
> (none)
>
> Reopened 2026-08-10T20:33:29Z by a +1 from @xm

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-gk][1] | recalibrating the diff-scoped lane's serial-runtime budget against real lane history. Same 'a committed perf budget no longer matches reality' shape and probably the same recalibration methodology, but a different budget file and a diffe... |
| related | [bead:sase-ip][2] | closed as canceled on 2026-08-10 after backlog triage judged the flat subprocess_run/subprocess_popen buckets too coarse to diagnose but not currently red. Its close reason says to reopen with a +1 when the subprocess_run budget is actua... |
| related | [bead:sase-iu][3] | the contract-manifest and contract-set budget failures that make the same full lane red today. Distinct root cause (stale committed manifest and an entry budget of 36 against 38 committed entries), but a worker running check-full to veri... |
| related | [bead:sase-jq][4] | same landing session's check-full run; sase-j0 tracks the earlier test-cost peak_worker_rss_kib contention failure in the same run, a distinct gate but the same root cause class (concurrent-agent machine contention on this shared host). |
| related | [bead:sase-mb][5] | the same scheduled CI run 31870783076 also failed test (3.13) only at the post-pytest test-cost budget gate. Distinct failure mode (suite cost budgets vs this node's 1.0s drain bound). |
| related | [bead:sase-nr][6] | 'just check-full is red on master' is the other standing whole-gate failure; keep the two separate, since that one is a budget overrun with named failing nodes and this one is a teardown failure after a green test report. |
| related | [bead:sase-u7][7] | The test-cost budget gate one recipe line earlier in check-full; a worker verifying this flake fix with check-full hits sase-j0's red gate first and never reaches the flake baseline gate. |
| related | [bead:sase-v3][8] | Adjacent footprint signal in the same ACE/Textual code: sase-j0 covers peak_worker_rss_kib and two ACE/Textual cost budgets. Different surface (test workers, not the live TUI), so not a duplicate. |
| related | file:explicit:dd04080e6454849285653bef | attached via sase artifact create --bead |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-gk/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ip/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-iu/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jq/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mb/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nr/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-u7/README.md
[8]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-v3/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-il.7.3 (epic sase-il.7) as a PROPOSED FOLLOW-UP and independently reproduced by sase-il.7's land agent.

REPRODUCTION: 'just check-full' on master 3420d1211 (workspace sase_12, 12 xdist workers, Python 3.14). Every lint gate, SASE validation, and committed-plan validation passed and the full pytest run itself passed; the run then failed only in 'just test-cost' at tools/check_test_cost_budgets, so check-full exits 1 with no test failure to point at:
- collection_seconds: actual 272.301 vs budget 15.000 (+15% tolerance 17.250) -- 18x over
- idle_seconds: actual 2754.083 vs budget 900.000 (1035.000) -- 3x over
- peak_worker_rss_kib: actual 1028064.000 vs budget 716800.000 (824320.000)
- total_file_wall_seconds: actual 4064.488 vs budget 2300.000 (2645.000)
- causes.ace_page_enter: actual 390.155 vs budget 230.000 (264.500)
- causes.textual_app_run_test_enter: actual 347.313 vs budget 250.000 (287.500)
Recording: ~/.sase/test-selection/gh_sase-org__sase/timings/cost/20260810T174607Z-3499929.json. sase-il.7.3 reported the same six-way failure at 2026-08-10T17:26Z from both 'just check-full' and an isolated 'just test-cost' (28455 passed / 10 skipped both times), so this is deterministic, not a flake.

WHY IT MATTERS: check-full is the pre-landing gate every epic land agent runs. It is currently red on clean master for a reason unrelated to any individual patch, so every landing agent must either dismiss it by hand or re-report it -- which is what has now happened twice in one day.

SCOPE: decide whether the budgets in tests/perf/baselines/test_cost_budgets.json are stale or the suite genuinely regressed, then act deliberately. Those limits were derived in sase-ib.5 from a measured 12.399s collection and 500632 KiB peak RSS (see the file's own 'notes' array) and have never been touched since ee9603d31 added them, while the suite has grown to ~28455 tests; a collection budget missed by 18x looks like a limit calibrated under different conditions (worker count, Python version, host) rather than a 250s regression. Either recalibrate against real recorded history -- and record how the numbers were derived, as the notes array already tries to -- or find and fix what grew. Check the ACE/Textual wait-idiom churn that landed today (ebd3a91bc, c49452c47 from epic sase-iy / sase-h8) before assuming drift, since causes.ace_page_enter and causes.textual_app_run_test_enter are two of the six failures.

VERIFY: 'just check-full' passes end to end on clean master, and tools/check_test_cost_budgets still fails when a real cost regression is introduced.

## Notes

[2026-08-10T17:48:52Z · sase-il.7.land] RELATED: sase-ip — closed as canceled on 2026-08-10 after backlog triage judged the flat subprocess_run/subprocess_popen buckets too coarse to diagnose but not currently red. Its close reason says to reopen with a +1 when the subprocess_run budget is actually exceeded; that has not happened here (subprocess_run is not among the six failures), so this task is the budget-overage defect and sase-ip remains the separate granularity improvement.

[2026-08-10T17:49:02Z · sase-il.7.land] RELATED: sase-gk — recalibrating the diff-scoped lane's serial-runtime budget against real lane history. Same 'a committed perf budget no longer matches reality' shape and probably the same recalibration methodology, but a different budget file and a different lane; whoever works one should look at the other.

[2026-08-10T17:49:12Z · sase-il.7.land] RELATED: sase-iu — the contract-manifest and contract-set budget failures that make the same full lane red today. Distinct root cause (stale committed manifest and an entry budget of 36 against 38 committed entries), but a worker running check-full to verify this task's fix will hit sase-iu's failures first unless it is already resolved.

[2026-08-10T18:58:04Z · sase-j0] Recalibrated tests/perf/baselines/test_cost_budgets.json against 8+ real just test-cost recordings (host athena, 2026-08-10 15:21Z-17:46Z+, 4-14 workers): added per_worker normalization to check_cost_budgets(), collection_cpu_seconds to build_cost_record()'s summary, and tools/check_test_cost_budgets --suggest. Verified: 27/27 tests in tests/test_test_cost.py pass; committed pre-epic baseline still fails recalibrated budgets on parser_create/textual_app_run_test_enter/yaml_load; a fresh just check-full run's own cost recording (20260810T185645Z) passes the recalibrated budgets cleanly (test cost gate: PASS); just check passes end to end. just check-full's only failure is the pre-existing, separately-tracked selection-health/flake-baseline gate driven by tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection (stale contract manifest), unrelated to this change, as anticipated by the plan's Known Blocker section.

[2026-08-11T13:32:14Z · xy] close_out_sase_ct_retirement measurement at db338f2ef: after opening the linked sase-core checkout and rebuilding local sase_core_rs to 0.24.5, just check-full passed end to end, including tools/check_test_cost_budgets. Latest cost record: /home/bryan/.sase/test-selection/gh_sase-org__sase/timings/cost/20260811T132350Z-3690654.json; 14 workers, 2528 files, 28931 nodes, per-test wall 2830.942s, collection 225.751s, worker wall 8369.100s, peak worker RSS 1072932 KiB. This run makes the cost gate green for this closure; leaving this task open for the owner because it still tracks prior master-wide cost redness and reopen history.

[2026-08-15T09:20:00Z · sase-m4.land--a] Scheduled master CI 31870783076 (https://github.com/sase-org/sase/actions/runs/31870783076, job 94979384784) on the same SHA d19d08641246a2b0f9276fded07d93004815d640 reproduced test (3.13) failing only after pytest completed, at the post-pytest test-cost gate: collection_cpu_seconds per worker 59.332 > 24.000; causes.ace_page_enter 684.039 > 480.000; causes.pilot_pause_delay 294.778 > 228.000; causes.textual_app_run_test_enter 553.580 > 420.000. causes.parser_create exceeded on earlier push run 31861402259 and did not exceed here. Ref file:explicit:0167861ff66ce13da5a5a282.

[2026-08-17T20:11:12Z · sase-oc.land] CORROBORATION (forwarded by the sase-oc land agent, not an independent run): phase sase-oc.6 hit this same test-cost budget failure at 2026-08-17T18:51Z on a diff touching only shell-completion emitter/test files — peak_worker_rss_kib, causes.ace_page_enter, parser_create, pilot_pause_delay, subprocess_run, and textual_app_run_test_enter all over baseline+15%, with the machine at load average 20-33 from concurrent just check/check-full runs in other sase_N workspaces. Recorded here rather than as a new task; no +1 because I did not reproduce it myself.

[2026-08-17T23:37:34Z · sase-ng.1.land--1] COST-GATE NUMBERS from the sase-ng.1 landing check-full (monitor 7jzhrte86141, workspace sase_13, master c89e5bbeb, 12 xdist workers, 2026-08-17T23:01-23:25Z). Not a new reporter count -- phases sase-ng.1.5 and sase-ng.1.6 already recorded +1s for this same gate; recording numbers only. Every lint/mypy/symvision gate passed and the full cost lane passed (32563 passed / 13 skipped / 0 failed in 1123.90s); check-full failed only in tools/check_test_cost_budgets, at the 15% local tolerance:
- collection_cpu_seconds (per worker): 27.000 vs 20.000 (+15% = 23.000)
- idle_seconds: 3617.473 vs 2900.000 (3335.000)
- peak_worker_rss_kib: 1407004.000 vs 1100000.000 (1265000.000)
- total_file_wall_seconds: 5332.068 vs 4000.000 (4600.000)
- causes.ace_page_enter: 556.202 vs 400.000 (460.000)
- causes.parser_create: 54.303 vs 35.000 (40.250)
- causes.pilot_pause_delay: 232.133 vs 190.000 (218.500)
- causes.subprocess_run: 614.409 vs 320.000 (368.000)
- causes.textual_app_run_test_enter: 478.373 vs 350.000 (402.500)
Recording: ~/.sase/test-selection/gh_sase-org__sase/timings/cost/20260817T232403Z-1797822.json

NEW SIGNAL WORTH A HUMAN LOOK: this run missed 9 keys where the two runs hours earlier on the same tree family missed only the usual 4. Re-checking all three recordings against the committed budgets at the same 15% local tolerance isolates the difference to host load, not the tree: 20260817T214659Z-353719.json (14 workers, 672s controller wall) and 20260817T223919Z-960787.json (14 workers, 754s) each miss exactly peak_worker_rss_kib / ace_page_enter / parser_create / textual_app_run_test_enter, while this one (12 workers, 1076s) adds the four wall-derived keys (idle_seconds, total_file_wall_seconds, subprocess_run, pilot_pause_delay) plus collection_cpu_seconds, which is divided by a smaller worker count. So the wall-derived keys are contention artifacts of a loaded host, and only the standing four are tree-attributable. Any budget work here should judge the wall-derived keys per-worker or under a controlled worker count, or they will keep flapping with host load. Did not raise any limit.

[2026-08-23T15:11:26Z · sase-s8.land] CORROBORATION (forwarded by the sase-s8 land agent, not an independent run; no +1 because I did not reproduce the cost gate myself): phase bead sase-s8.4 recorded this same gate as a PROPOSED FOLLOW-UP after its landing check-full. Monitor dt6qs6frtzr9, workspace sase_12, master ab73c8498, 2026-08-23T14:09-14:38Z. Every lint gate and the functional lane passed (36312 passed, 12 skipped); check-full exited 1 only in tools/check_test_cost_budgets at the 15% local tolerance. Cost record /home/bryan/.sase/test-selection/gh_sase-org__sase/timings/cost/20260823T143358Z-3270738.json:
- idle_seconds: 4099.571 vs 3200.000 (3680.000)
- total_file_wall_seconds: 6182.340 vs 4700.000 (5405.000)
- causes.ace_page_enter: 650.223 vs 540.000 (621.000)
- causes.pilot_pause_delay: 291.747 vs 230.000 (264.500)
- causes.textual_app_run_test_enter: 566.050 vs 470.000 (540.500)
Same shape as the 2026-08-17 sase-ng.1 numbers: collection and RSS are now inside budget, but idle/wall and the three ACE/Textual cause buckets are still over. sase-s8's diff is a new sase agent wait CLI plus a presentation-neutral engine and adds no Textual or ACE work, so it is not the source.

[2026-08-25T21:58:51Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ip

[2026-08-25T21:58:52Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-gk

[2026-08-25T21:58:53Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-iu

[2026-10-26T18:00:47Z · 14m] Backlog triage 2026-10-26: sase-xc and sase-11a were closed as duplicates of this bead. Current state: the newest local cost record (timings/cost/20260919T182806Z) still fails 4 hard budgets in tests/perf/baselines/test_cost_budgets.json (ace_settle_pilot.cpu, parser_create.cpu, pilot_pause_delay.cpu, subprocess_run.count 53787 > 52000), and the CI Telemetry test-cost job (moved off Full CI by 05c0e5886e) is cancelled at its 180-min cap every run (40213624649, 40332111568). The in_progress holder agent sase-j0 is no longer running.

[2026-11-28T07:38:37Z · sase-1vn.land] RESOLVED by epic sase-1vn phase sase-1vn.2 (commit 1b461588eb, cost_budgets=rebaseline), verified by the sase-1vn land agent on master 8610438838.

The committed budgets in tests/perf/baselines/test_cost_budgets.json were re-measured from a fresh isolated 4-worker full recording (file:explicit:0c6bf85783f13300e8d3c47c, monitor log file:explicit:1fa482f4cf347ac59b28ab35; 63,822 nodes). The phase classified the misses as suite growth: file CPU +5.1%, per-cause CPU +2.7-8.8%, largest file 1.88% of CPU, no named per-file regression. Wall-derived keys are now advisory, with cpu/count companions, so host load no longer flips the hard gate. Both local and CI replays of that recording pass.

Land-agent check: I replayed the CI Telemetry test-cost recording uploaded by scheduled run 46071761552 @1b461588eb with `tools/check_test_cost_budgets --ci`. It exits 0: hard budgets pass, advisories only. tests/test_test_cost_committed_budgets.py still fails doctored hard-budget overages (test_real_cli_rejects_doctored_hard_budget_overages, test_every_committed_budget_flags_a_doubled_metric). The epic's 322 regression tests pass on 8610438838.

The CI Telemetry test-cost job now finishes inside its 180-minute cap (2:03:14 for 63,676 tests in run 46071761552). Its only remaining red is the global leak-detector gate on sase.config.core._live_config_token_refresh_threads, which is tracked separately by open bead sase-1vg; evidence was added there. The workflow-level 'cancelled' conclusion comes from the separate contention-test job's 90-minute cap, not from test-cost.

## +1 Evidence

> **+1** by `xi` · 2026-08-10 14:40:08 EDT
> **Observed since:** 2026-08-10 14:11:05 EDT
>
> Independent reproduction while verifying context_plan_lane_above_bead_lane on 2026-08-10 in workspace sase_14. First just check-full run failed three unrelated pass-in-isolation tests, then the exact nodes passed on immediate targeted rerun; a second just check-full run passed all pytest nodes (28475 passed / 10 skipped) but still failed only the test-cost budget gate. Exceeded budgets: collection_seconds 219.842 > 17.250 tolerated, idle_seconds 2151.377 > 1035.000, peak_worker_rss_kib 1068688 > 824320, total_file_wall_seconds 3415.118 > 2645.000, causes.ace_page_enter 361.979 > 264.500, causes.textual_app_run_test_enter 327.178 > 287.500. The lane-order patch touches SASE CONTEXT presentation constants/docs/tests/goldens, not test-cost budgets or TUI startup harness code.
>
> **References:** file:explicit:5ea079395bf711ce2dd71f71

> **+1** by `xm` · 2026-08-10 16:33:29 EDT
> **Observed since:** 2026-08-10 16:33:29 EDT
>
> Independent post-close reproduction while verifying model_alias provenance on 2026-08-10. This workspace contains the recalibration fix commit c8e4016c7. just check-full passed fmt, lint, SASE validation, committed plans, and the full pytest test-cost lane itself (28546 passed / 10 skipped), then failed only the recalibrated test-cost budget gate on peak_worker_rss_kib: actual 1325528 KiB exceeded budget 1100000 KiB + 15% tolerance (1265000 KiB). The model-alias patch touches directive metadata, scan wire fields, model display rendering, docs, and focused tests; it does not touch test-cost budgets or pytest worker memory behavior.
>
> **References:** file:explicit:4b47674d950e36f81477c605

> **+1** by `sase-jo.land` · 2026-08-11 11:41:23 EDT
> **Observed since:** 2026-08-11 10:39:36 EDT
>
> Independent reproduction while landing epic sase-jo's amend-footer follow-up fix on 2026-08-11 (workspace sase_10, base commit ccd34ae92, uncommitted local changes to src/sase/vcs_provider/plugins/_git_core_ops.py + 3 test files, not test-cost tooling). First 'just check-full' run failed only at test-cost: peak_worker_rss_kib actual 1342924 KiB exceeded budget 1100000 + 15% tolerance (1265000 KiB); all pytest nodes themselves passed. Confirmed heavy concurrent contention at the time: load average 13-19, 'ps aux' showed 4+ concurrent 'sase ace(run)' agent processes, an active release-mode rustc build of sase_core_rs in sibling workspace sase_12, and a root rsync hourly backup job. Immediate retry of 'just test-cost' alone (no code changes) passed cleanly: 'test cost budgets passed'. This patch touches only commit-amend footer preservation, not test-cost tooling or worker memory behavior.

> **+1** by `ym` · 2026-08-12 11:56:16 EDT
> **Observed since:** 2026-08-12 11:12:16 EDT
>
> Independent reproduction while verifying lazy_sidecar_ref_materialization on 2026-08-12 in workspace 15. just check-full passed fmt, ruff, mypy, pyscripts, test-wait, changelog, terminology, symvision, toobig, SASE validation, committed plans, and the full pytest cost lane itself (29107 passed / 15 skipped), then failed only the test-cost budget gate: causes.subprocess_run actual 389.409s exceeded budget 320.000s + 15% tolerance (368.000s). Current patch touches artifact-ref prompt sidecar materialization and focused tests, not test-cost accounting or subprocess-heavy suites. Cost record: /home/bryan/.sase/test-selection/gh_sase-org__sase/timings/cost/20260812T155524Z-3920333.json

> **+1** by `sase-k2.4` · 2026-08-12 14:34:19 EDT
> **Observed since:** 2026-08-12 12:56:04 EDT
>
> Independent reproduction during mirrored_bead_status_sync verification on 2026-08-12. SASE_PYTEST_WORKERS=4 just check-full passed fmt, every lint gate, SASE validation, committed plans, and the full pytest cost lane itself (29216 passed / 10 skipped), then failed only the test-cost budget gate: causes.pilot_pause_delay actual 223.567s exceeded budget 190.000s + 15% tolerance (218.500s). Current patch touches external issue mirroring, CLI/docs, and focused mirror tests, not ACE pilot waits or test-cost accounting. Cost record: /home/bryan/.sase/test-selection/gh_sase-org__sase/timings/cost/20260812T182841Z-2711915.json

> **+1** by `ys` · 2026-08-12 14:55:28 EDT
> **Observed since:** 2026-08-12 13:31:14 EDT
>
> Independent recurrence during approved glossary_long_memory verification on 2026-08-12 in workspace 14. After refreshing the linked sase-core checkout to v0.26.5 and rebuilding, just check-full passed fmt, markdown, keep-sorted, ruff, mypy, pyscripts, test-waits, changelog, patch/stitch terminology, symvision, toobig, SASE validation, committed plans, and the full pytest cost lane itself with 29242 passed and 10 skipped. It then failed only the test-cost budget gate: peak_worker_rss_kib actual 1401032 KiB exceeded budget 1100000 KiB plus 15 percent tolerance 1265000 KiB. The glossary migration touches memory rendering, docs, generated agent instruction files, and focused xprompt labels, not pytest worker memory behavior. Cost record path printed by the run: /home/bryan/.sase/test-selection/gh_sase-org__sase/timings/cost/20260812T185404Z-3334921.json.

> **+1** by `sase-ky.land` · 2026-08-13 20:12:43 EDT
> **Observed since:** 2026-08-13 19:29:33 EDT
>
> Corroborated by epic sase-ky's land phase (sase-ky.5), which recorded this as a PROPOSED FOLLOW-UP twice on 2026-08-13 (22:27Z and 23:06Z) and was forwarded here by sase-ky.land rather than filed as a new task. Repeated 'just check-full' runs passed all 29,706 non-visual tests with a clean global leak detector, and the run then failed only at tools/check_test_cost_budgets. sase-ky.5's added observation is about the failure MODE rather than the budget values: its runs failed while other workspaces' cost and visual lanes were concurrently active, which reduced the effective worker count and inflated the idle/startup/subprocess timing buckets well beyond tolerance. That points at a second contributor alongside this bead's stale-calibration hypothesis -- the budgets are wall-clock/idle measures taken on a shared host with no notion of concurrent lanes, so even correctly recalibrated numbers will flap whenever two agents run cost lanes at once. Worth deciding explicitly in this bead's scope whether test-cost should serialize against other cost lanes, normalize by observed worker count, or measure something contention-independent.

> **+1** by `002--5` · 2026-08-13 20:57:44 EDT
> **Observed since:** 2026-08-13 20:55:31 EDT
>
> Independent recurrence during proc-schema compatibility verification on 2026-08-14 in workspace sase_18. Monitor 3hpmbqb3gfhb ran 'just check-full' after the task/proc wire compatibility fix; every lint/validation gate passed and the full pytest cost lane itself passed with 29841 passed / 10 skipped, then tools/check_test_cost_budgets failed only the cost budget gate: idle_seconds 3512.829 > tolerated 3335.000, total_file_wall_seconds 5041.962 > tolerated 4600.000, causes.pilot_pause_delay 226.663 > tolerated 218.500. The compatibility diff touches task/proc wire normalization and tests, not ACE pilot waits or suite-cost accounting.
>
> **References:** file:explicit:5b725c054e750c3bdbd36c57

> **+1** by `sase-m4.land--a` · 2026-08-15 00:44:16 EDT
> **Observed since:** 2026-08-15 00:41:34 EDT
>
> Independent CI recurrence while observing finish_github_actions_stabilization: master CI run 31861402259 for d19d08641246a2b0f9276fded07d93004815d640 failed job test (3.13), step Run tests, only at the post-pytest test-cost budget gate after pytest completed. Exceeded budgets: collection_cpu_seconds per worker 62.124 > 24.000 tolerated; causes.ace_page_enter 736.903 > 480.000; causes.parser_create 50.173 > 42.000; causes.pilot_pause_delay 329.309 > 228.000; causes.textual_app_run_test_enter 619.081 > 420.000. The landed stabilization commit 5601920c9 is an ancestor of d19d0864, but intervening commits are Artifacts/agent/monitor/TUI work and perf-floors/lint/Python 3.12/Python 3.14 passed; this is not attributable to the stabilization diff.

> **+1** by `sase-m9.2.1.6.land` · 2026-08-15 12:36:25 EDT
> **Observed since:** 2026-08-15 12:31:25 EDT
>
> Proposed by phase sase-m9.2.1.6.3 during unified proc-platform landing and independently verified by land agent sase-m9.2.1.6.land on clean master 8902cb5e5. Monitor ssc7fa54rekp completed the full non-visual pytest lane with 30373 passed and 10 skipped, then just check-full failed only tools/check_test_cost_budgets: causes.pilot_pause_delay 229.572s exceeded 218.500s tolerated and causes.textual_app_run_test_enter 406.613s exceeded 402.500s tolerated. The epic commits ca93686a6/ffce3c842 change the core dependency floor, proc lifecycle validation, proc wait reconciliation, and proc tests—not ACE/Textual timing or cost budgets. This is the same master-wide post-pytest budget defect already owned by sase-j0, so no new task is warranted.
>
> **References:** file:explicit:bfd8e739aa810bf321521c79

> **+1** by `02j` · 2026-08-15 14:11:44 EDT
> **Observed since:** 2026-08-15 13:23:57 EDT
>
> Independent recurrence while verifying nested epic landing prompt changes on 2026-08-15 in workspace sase_13. Focused xprompt tests passed and just check passed, then required just check-full passed all lint/SASE/committed-plan gates and the full non-visual pytest lane itself (30392 passed, 11 skipped). It failed only tools/check_test_cost_budgets: causes.ace_page_enter 486.070s exceeded 460.000s tolerated, causes.pilot_pause_delay 222.863s exceeded 218.500s tolerated, and causes.textual_app_run_test_enter 433.083s exceeded 402.500s tolerated. The local change touches only built-in bead prompt text and xprompt contract tests, not ACE/Textual timing or test-cost accounting.
>
> **References:** file:explicit:ee4c1587e447fe70c3d1064d

> **+1** by `02s--1` · 2026-08-15 16:06:11 EDT
> **Observed since:** 2026-08-15 16:02:25 EDT
>
> Independent recurrence while verifying snippet_first_list_tab_fallback on 2026-08-15 at commit f86373aed. Focused prompt suites passed, and the required monitored just check-full (monitor kww27xt1m5je) passed lint/SASE/committed-plan gates and the full non-visual pytest lane itself (30439 passed, 10 skipped). It then failed only tools/check_test_cost_budgets: idle_seconds 3516.352 > tolerated 3335.000, total_file_wall_seconds 5043.355 > tolerated 4600.000, causes.ace_page_enter 465.069 > tolerated 460.000, and causes.textual_app_run_test_enter 417.474 > tolerated 402.500. The implementation diff touches prompt Tab/list/snippet dispatch, docs, and focused tests, not test-cost accounting, worker timing, or ACE/Textual startup harness code.
>
> **References:** file:explicit:9e25b6d98a26d6cd11af9e95

> **+1** by `02z--1` · 2026-08-15 20:14:56 EDT
> **Observed since:** 2026-08-15 20:12:19 EDT
>
> Independent recurrence while verifying the tribe-only persistence leak fix on 2026-08-15 at commit ca600192c. Required monitored just check-full reached the post-pytest test-cost gate and failed only three aggregate causes: ace_page_enter 472.403s > 460.000s tolerated, parser_create 42.616s > 40.250s, and textual_app_run_test_enter 413.754s > 402.500s. The patch changes one persistence-lock predicate and adds two focused tests; both changed test files record no contribution to any failing cause. The immediately preceding cost recording before this commit was worse on all three (476.357s, 47.128s, 421.236s), establishing that the budget failure predates and is unrelated to the tribe fix. Focused verification passes 26 tests and leaves no repository-root agent-tribes directory.
>
> **References:** file:explicit:f4d9d5d28fd264fd142831ca

> **+1** by `sase-n8.1` · 2026-08-16 13:08:53 EDT
> **Observed since:** 2026-08-16 11:53:14 EDT
>
> Independent recurrence while verifying alias-trail provenance on 2026-08-16. Focused alias/metadata tests passed, and inline just check-full passed all lint/SASE/committed-plan gates plus the full non-visual pytest lane itself (31132 passed, 11 skipped), then failed only tools/check_test_cost_budgets: collection_cpu_seconds per worker 25.476 > tolerated 23.000, idle_seconds 4942.336 > tolerated 3335.000, total_file_wall_seconds 7040.481 > tolerated 4600.000, causes.ace_page_enter 619.656 > tolerated 460.000, causes.parser_create 42.707 > tolerated 40.250, causes.pilot_pause_delay 239.461 > tolerated 218.500, causes.subprocess_run 433.383 > tolerated 368.000, and causes.textual_app_run_test_enter 533.179 > tolerated 402.500. The diff threads model-alias provenance through launch/default metadata and tests; it does not change test-cost accounting, ACE/Textual timing, parser creation, or subprocess-heavy suites.
>
> **References:** file:explicit:1ad8388625f2a55b59f0d503

> **+1** by `sase-nb.11.land--1` · 2026-08-16 22:55:19 EDT
> **Observed since:** 2026-08-16 22:51:39 EDT
>
> Independent recurrence on master ec2cc1912 while landing epics sase-nb and sase-nb.11 (monitored 'just check-full', 13m12s). Every lint gate, SASE validation, and committed-plan validation passed; the full non-visual pytest lane passed (31843 passed, 11 skipped, 674.09s) and the global leak detector reported 0 poisoning changes. The run then failed only tools/check_test_cost_budgets, on two keys: peak_worker_rss_kib 1399756.000 > tolerated 1265000.000 (limit 1100000) and causes.textual_app_run_test_enter 409.229 > tolerated 402.500 (limit 350). Recording: ~/.sase/test-selection/gh_sase-org__sase/timings/cost/20260817T025118Z-403005.json.
>
> TREND WORTH NOTING FOR WHOEVER FIXES THIS: this is the narrowest failure set recorded on this bead so far (2 keys, vs six on 2026-08-10 and eight on 2026-08-16T17:08Z), and the recording reports cost-delta -529.330s (-14.1%) against prior timings, so suite wall time is falling while peak worker RSS climbs. c8e4016c7 recalibrated the budgets on 2026-08-10 against a sample the file's own notes array records as 28,380-28,470 nodes; the suite is now 31,843 nodes (+12%) six days later, and peak RSS is the key that moved most (1028064 KiB when this bead was filed -> 1399756 KiB now, +36%). textual_app_run_test_enter is only 1.7% past tolerance and actually fell 3.0% versus the previous recording. That pattern says the recalibration methodology holds but the limits track a growing suite and need either a growth-aware derivation or a periodic re-derivation step, not another one-off raise.
>
> The landing diff is not implicated: ec2cc1912 only privatizes two feature-flag symbols and moves a test seam (8 files, net -3 source lines) and contributes to no failing cause.
>
> **References:** file:explicit:33f68d0b76ea30d046ed2223

> **+1** by `04l--2` · 2026-08-17 09:23:40 EDT
> **Observed since:** 2026-08-17 09:20:45 EDT
>
> Independent recurrence while verifying monitor_node_under_starter on 2026-08-17 in workspace sase_16. just check-full (monitor wympg74r22rq) failed only at the known stale o8.3/o8.4 --epic-symbol lint (sase-o7). Remaining check-full steps then ran just test-cost (monitor 9mp1g9hehqgv, 8 workers, 31955 items): 31946 passed, 10 skipped in 1448.80s, then tools/check_test_cost_budgets failed only on suite-wide keys: collection_cpu_seconds per worker 24.823 > 24.000 tolerated; peak_worker_rss_kib 1771264 > 1320000 tolerated (limit 1100000); causes.ace_page_enter 517.738 > 480.000; causes.parser_create 44.665 > 42.000; causes.textual_app_run_test_enter 453.156 > 420.000. Top files for the failing causes are plugins browser, ace-testing, vim-key containment, and parser tests — not the Agents-tab nesting change. Local diff is projection/fold/monitor-member work; it does not touch test-cost accounting, ACE page enter, parser creation, or worker RSS. Same master-wide post-pytest budget defect already owned by sase-j0.
>
> **References:** file:explicit:071ec20374b7036a7814e11f

> **+1** by `sase-o7--1` · 2026-08-17 09:57:53 EDT
> **Observed since:** 2026-08-17 09:49:46 EDT
>
> Independent reproduction 2026-08-17 while verifying sase-o7 close-time leftover --epic-symbol discovery. just check-full (monitor 8kh80tpm9f9r) passed every lint gate and the full pytest run (31998 passed / 11 skipped in 913.85s) then failed only at just test-cost. This tree's uncommitted work is bead CLI leftover discovery (Justfile re-key of one sase-o8 whitelist line plus new bead epic-symbols/close-refusal code) and does not touch ACE page construction, Textual run_test, subprocess-heavy tests, or the cost harness.
>
> Exceeded (CI 20% tolerance):
> - peak_worker_rss_kib: 1397816 > 1320000
> - causes.ace_page_enter: 545.917 > 480
> - causes.parser_create: 47.175 > 42
> - causes.pilot_pause_delay: 236.907 > 228
> - causes.subprocess_run: 397.043 > 384
> - causes.textual_app_run_test_enter: 472.548 > 420
>
> Recording: ~/.sase/test-selection/gh_sase-org__sase/timings/cost/20260817T134834Z-3330235.json
> parser_create delta vs prior recording was -21.4% (faster), so this is the standing master-red cost gate, not a regression from sase-o7.
>
> sase-o7's own 34 unit/CLI tests pass. Did not raise test-cost limits (notes forbid hiding a one-off). subprocess_run is now among the misses (it was not in sase-j0's original six); leaving sase-ip closed because the desired remediation here is the already-in-progress budget/recalibration work, not splitting that bucket.
>
> **References:** file:explicit:f1f7af7283734f11589594cf

> **+1** by `sase-o8.land--1` · 2026-08-17 10:01:23 EDT
> **Observed since:** 2026-08-17 09:58:20 EDT
>
> Reproduced again by the land agent for epic sase-o8 on clean master 5abf9eb64 (workspace sase_14, 12 xdist workers, Python 3.14). All 14 lint gates, SASE validation and committed-plan validation passed and the full pytest run passed (32019 passed / 11 skipped in 948.96s); check-full then failed only in 'just test-cost'. Budgets have been recalibrated upward since the original report but the suite still exceeds all of them, and three cause budgets that were previously green now fail too:
> - collection_cpu_seconds (per worker): actual 23.081 vs budget 20.000 (+15% tolerance 23.000)
> - peak_worker_rss_kib: actual 1395384.000 vs budget 1100000.000 (1265000.000)
> - total_file_wall_seconds: actual 4921.926 vs budget 4000.000 (4600.000)
> - causes.ace_page_enter: actual 544.140 vs budget 400.000 (460.000)
> - causes.parser_create: actual 45.569 vs budget 35.000 (40.250)  [NEW vs sase-j0's original six]
> - causes.pilot_pause_delay: actual 233.979 vs budget 190.000 (218.500)  [NEW]
> - causes.subprocess_run: actual 412.087 vs budget 320.000 (368.000)  [NEW]
> - causes.textual_app_run_test_enter: actual 471.048 vs budget 350.000 (402.500)
> Recording: ~/.sase/test-selection/gh_sase-org__sase/timings/cost/20260817T135639Z-3527216.json. Epic sase-o8 added no tests to any top-cost list, so this remains unrelated to the landing patch.

> **+1** by `sase-mv--2` · 2026-08-17 11:22:46 EDT
> **Observed since:** 2026-08-17 11:11:24 EDT
>
> Independent reproduction on 2026-08-17 while implementing sase-mv (config-cache ambient reader / proc-observer drain) in workspace sase_27. just check-full monitor br9zpse8a1qq passed every lint/SASE/committed-plan gate and the full pytest cost lane itself (32037 passed, 12 skipped, 32048 items, 8 workers, 1159.78s) then failed only tools/check_test_cost_budgets:
>
> - peak_worker_rss_kib: 1771276 > 1320000 tolerated (limit 1100000)
> - causes.ace_page_enter: 480.726 > 480.000 tolerated (limit 400)
> - causes.textual_app_run_test_enter: 425.186 > 420.000 tolerated (limit 350)
>
> Recording: ~/.sase/test-selection/gh_sase-org__sase/timings/cost/20260817T151103Z-620023.json
>
> This is the standing 8-worker RSS/AcePage pattern, not a regression from the sase-mv drain. The same host's other recordings today all miss the same three keys: 14-worker peaks sit at ~1.39 GiB / ace_page_enter 504-557s / textual enter 437-484s; the other 8-worker recording (20260817T132012Z) is 1771264 KiB / 517.7s / 453.2s. This run's AcePage enter (480.7s) and textual enter (425.2s) are the best of the day's eight recordings. The sase-mv tree only stops leaked sase-ace-proc-observer threads and hardens config-cache assertions; it does not touch test-cost accounting, AcePage construction cost, or worker RSS. Did not raise limits (budget notes forbid hiding a one-off; this is the already-in-progress sase-j0 recalibration).
>
> **References:** file:explicit:af69032c96f53541e8cf80a8

> **+1** by `sase-oo.land--1` · 2026-08-17 14:16:46 EDT
> **Observed since:** 2026-08-17 14:05:07 EDT
>
> Independent reproduction by the land agent for epic sase-oo (statistics-tab accuracy round two) on 2026-08-17 in workspace sase_13, tree = master 5e58fb1c8 plus an uncommitted sase-core-rs floor bump. Monitor s7j4kkmyjsqw ran 'just check-full && just test-visual': every lint gate, SASE validation and committed-plan validation passed, the full pytest cost lane passed (32453 passed / 13 skipped in 1095.92s, 14 workers, Python 3.14), and check-full then failed only in tools/check_test_cost_budgets:
> - peak_worker_rss_kib: actual 1407992.000 vs budget 1100000.000 (+15% tolerance 1265000.000)
> - causes.ace_page_enter: actual 509.916 vs 400.000 (460.000)
> - causes.ace_settle_pilot: actual 429.581 vs 340.000 (391.000)  [NEW vs sase-j0's original six and vs the sase-o8.land--1 list]
> - causes.parser_create: actual 43.568 vs 35.000 (40.250)
> - causes.pilot_pause_delay: actual 231.321 vs 190.000 (218.500)
> - causes.textual_app_run_test_enter: actual 447.133 vs 350.000 (402.500)
> Recording: ~/.sase/test-selection/gh_sase-org__sase/timings/cost/20260817T180434Z-4078827.json (registered as the attached ref).
>
> NOT CAUSED BY THE LANDING PATCH: I checked all eight retained host-local recordings against the committed budgets. Every one fails, including 20260817T114051Z-612249.json recorded at 07:40 EDT — before epic sase-oo's first commit (56dbeb2f6, 12:31 EDT) — with the same peak-RSS / ace_page_enter / parser_create / textual_app_run_test_enter misses. Epic sase-oo added no file to any top-cost list; tests/ace/tui/test_statistics_pane_interactions.py is 19.4s CPU, ~0.4%% of the lane.
>
> CALIBRATION DRIFT EVIDENCE for whoever works this: the committed budgets' own notes record a sample of 28,380-28,470 collected nodes (2026-08-10, commit c8e4016c7); 'tools/check_test_cost_budgets --suggest' over the current eight recordings reports 31,891-32,465 nodes, i.e. +14%% suite growth in one week, and suggests ace_page_enter 480, ace_settle_pilot 380, parser_create 43, pilot_pause_delay 210, subprocess_run 360, textual_app_run_test_enter 420. --suggest emits no summary block, so peak_worker_rss_kib (min 1393040, median 1396946, max 1771276 KiB against the 1100000 limit) still needs a human judgment call: 8-worker runs peak at ~1.77 GiB while 14-worker runs peak at ~1.39 GiB, which looks like per-worker RSS growth rather than parallel-width cost, so a leak check should come before raising that limit. Did not raise any limit myself (the budget notes forbid hiding a regression), and did not file a new task since this bead is the in-progress remediation.
>
> **References:** file:explicit:342a77a05e34eeb27e418041

> **+1** by `sase-ng.1.5--1` · 2026-08-17 17:49:42 EDT
> **Observed since:** 2026-08-17 17:47:29 EDT
>
> Reproduced 2026-08-17T21:47Z on bead sase-ng.1.5 (dead-code removal in ACE TUI launch modules, no perf-relevant code touched): just check-full's own pytest run passed cleanly (32542 passed, 13 skipped, 0 failed) and every lint/mypy/symvision gate passed; only tools/check_test_cost_budgets failed, over budget+15% on peak_worker_rss_kib (1415324 vs 1265000), causes.ace_page_enter (468.782 vs 460.000), causes.parser_create (46.310 vs 40.250), and causes.textual_app_run_test_enter (411.086 vs 402.500). Recording: /home/bryan/.sase/test-selection/gh_sase-org__sase/timings/cost/20260817T214659Z-353719.json

> **+1** by `sase-ng.1.6--1` · 2026-08-17 18:41:40 EDT
> **Observed since:** 2026-08-17 18:39:53 EDT
>
> Independent reproduction by sase-ng.1.6 sweep on 2026-08-17T22:39Z (workspace sase_13, tree 65b72d43a, host athena, 14 xdist workers, Python 3.14). Monitor qh5eys9j2z57 ran just check-full: every lint gate passed (ruff, mypy, flags, pyscripts, changelog, terminology, toobig, symvision), SASE/committed-plan validation passed, and the full pytest cost lane passed (32542 passed / 13 skipped / 0 failed in 756.66s; 32554 collected nodes, 2893 files). check-full then failed only in tools/check_test_cost_budgets:
>
> - peak_worker_rss_kib: actual 1414600.000 vs budget 1100000.000 + 20% tolerance (1320000.000)
> - causes.ace_page_enter: actual 498.723 vs budget 400.000 + 20% (480.000)
> - causes.parser_create: actual 50.328 vs budget 35.000 + 20% (42.000)
> - causes.textual_app_run_test_enter: actual 429.811 vs budget 350.000 + 20% (420.000)
>
> pilot_pause_delay (217.237) and ace_settle_pilot (358.161) stayed inside tolerance. Recording: ~/.sase/test-selection/gh_sase-org__sase/timings/cost/20260817T223919Z-960787.json (registered as the attached ref).
>
> NOT CAUSED BY THIS EPIC: sase-ng.1 retired dead ACE launch/cleanup bodies; it does not touch test-cost accounting, AcePage construction, parser create, or worker RSS. Phase sase-ng.1.5 already recorded the same four-key miss on this SHA at 21:47Z (peak 1415324 / ace_page_enter 468.782 / parser_create 46.310 / textual enter 411.086). This is the standing master-red cost gate, not a regression from the sweep. Did not raise limits.
>
> **References:** file:explicit:d018ed725069a325d084c5eb

> **+1** by `sase-r0.land` · 2026-08-19 18:14:07 EDT
> **Observed since:** 2026-08-19 18:04:59 EDT
>
> PROPOSED BY sase-r0.8 while landing tmux Agent polish. just check-full 34714 passed then tools/check_test_cost_budgets failed: ace_page_enter 605.1 / pilot_pause_delay 259.9 / textual_app_run_test_enter 521.6 exceeded 490+20%/210+20%/430+20%. 7 of 8 athena recordings that day missed the same three keys. This polish added only non-ACE parity tests plus a visual-only snapshot, not AcePage enter cost. Same standing host-load / suite-growth miss this in-progress bead already owns.

> **+1** by `08a--1` · 2026-08-19 18:33:03 EDT
> **Observed since:** 2026-08-19 18:25:35 EDT
>
> Independent reproduction on 2026-08-19 while verifying the already-implemented xlarge_grok_xhigh tale (workspace sase_14). just check-full (monitor 5dns4vhfkpxt) passed every lint/SASE/committed-plan gate and the full pytest cost lane (34767 passed / 12 skipped / 0 failed in 945.84s, 14 workers, 34778 nodes) then failed only tools/check_test_cost_budgets:
>
> - causes.pilot_pause_delay: actual 257.720 exceeds budget 210.000 + 20% tolerance (252.000)
>
> Recording: ~/.sase/test-selection/gh_sase-org__sase/timings/cost/20260819T222428Z-330323.json
>
> NOT CAUSED BY THIS TALE: the uncommitted diff is only the shipped @xlarge Grok candidate (@max -> @xhigh), two docs paragraphs, the generated alias table, and one renamed real-defaults test. It does not touch ACE TUI, Pilot.pause, or test-cost accounting. All 8 retained athena recordings from 2026-08-19 (20:09Z-22:24Z) miss the same key: pilot_pause_delay min 253.945 / median 263.994 / max 287.121 against 210+20%=252. Suite node count is 34,551-34,778 vs the committed-budget sample of 32,554-32,667. Did not raise any limit (budget notes forbid hiding a one-off; this is the standing sase-j0 recalibration).
>
> **References:** file:explicit:85ed476655eb5f13cce87115

> **+1** by `sase-qv.8.land_2` · 2026-08-19 18:37:27 EDT
> **Observed since:** 2026-08-19 18:26:15 EDT
>
> Independent reproduction from closed epic phase sase-qv.8.2--1 (2026-08-19). just check-full: every lint gate passed and 34708 passed / 13 skipped in 3827s, then tools/check_test_cost_budgets failed (collection_seconds/w 78.714, wall 5714, ace_page_enter 647, settle 408.7, parser 69.7, pause 267.9, textual enter 564.3). Host load 25-35 with concurrent pytest (including 2-day 26-worker test-contention). Recording 20260819T220310Z-3235935.json. Phase did not raise limits or rebaseline unrelated PNG goldens. Same cost-budget gate that makes check-full red on master; not caused by regenerating the family-conversation monitor PNG.

> **+1** by `sase-rd.land` · 2026-08-20 12:17:58 EDT
> **Observed since:** 2026-08-20 12:13:44 EDT
>
> PROPOSED BY phase sase-rd.5 (agent sase-rd.5--1) on 2026-08-20: just check-full passed 35179 tests, then tools/check_test_cost_budgets failed only on causes.ace_page_enter 611.6>588, pilot_pause_delay 253.2>252, and textual_app_run_test_enter 534.9>516. Snippet files contributed 0s ace_page_enter; committed budgets were calibrated at 32554-32667 nodes while this run had about 35190. Same suite-growth/recalibration defect already owned here.

> **+1** by `08p` · 2026-08-20 14:29:29 EDT
> **Observed since:** 2026-08-20 13:32:08 EDT
>
> Independent reproduction on 2026-08-20 after implementing prompt-stash cursor restore. Full pytest (just test-scoped, escalated) passed 35291. Isolated just test-cost then failed only at tools/check_test_cost_budgets: causes.ace_page_enter 591.819 vs 490+20% (588.000) and causes.textual_app_run_test_enter 526.939 vs 430+20% (516.000). Prompt-stash tests are not in the top AcePage/run_test files (those are plugins browser, artifacts, statistics, test_ace_testing). Recording: ~/.sase/test-selection/gh_sase-org__sase/timings/cost/20260820T182836Z-1142722.json.

> **+1** by `sase-ri.land` · 2026-08-21 06:00:49 EDT
> **Observed since:** 2026-08-21 05:57:42 EDT
>
> Forwarded PROPOSED FOLLOW-UP from sase-ri.3: just check-full failed only test-cost budgets (ace_page_enter, pilot_pause_delay, textual_app_run_test_enter) while overlapping another full-suite lane; same contention-sensitive suite-cost defect tracked here.

> **+1** by `0b1--1` · 2026-08-22 12:48:52 EDT
> **Observed since:** 2026-08-22 12:27:14 EDT
>
> Independent reproduction while verifying approved land-only epic retry on 2026-08-22. just check-full monitor jtyh4qdfgbj3 passed all functional pytest nodes, 36079 passed and 12 skipped, then failed only tools/check_test_cost_budgets: causes.ace_page_enter 628.958 > tolerated 621.000, causes.parser_create 60.604 > tolerated 59.800, causes.textual_app_run_test_enter 551.471 > tolerated 540.500. Immediate standalone just test-cost on the unchanged tree also passed pytest, 36079 passed and 12 skipped, and failed the same budget gate plus suite wall/idle: idle_seconds 4522.538 > 3680.000, total_file_wall_seconds 6590.414 > 5405.000, causes.ace_page_enter 661.656 > 621.000, causes.parser_create 62.605 > 59.800, causes.textual_app_run_test_enter 568.500 > 540.500. The local diff touches bead work planner/facade/docs/tests for land-only epic retry, not ACE/Textual startup, parser creation, or cost budgets, so this corroborates the standing suite-cost drift tracked here.
>
> **References:** file:explicit:06a3385747fca927f51b198b

> **+1** by `sase-tk.land` · 2026-08-25 12:59:57 EDT
> **Observed since:** 2026-08-25 12:40:24 EDT
>
> Independent reproduction while landing epic sase-tk on current master. just check and 66 focused admission/workspace/AXE tests passed; standalone just test-cost failed deterministically against the latest full-suite recording (36936 nodes): total_file_cpu_seconds 2569.895 > 2250 hard tolerance, ace_page_enter CPU 812.116 > 737.5, ace_settle_pilot CPU 385.691 > 362.5, pilot_pause_delay CPU 334.434 > 312.5, and textual_app_run_test_enter CPU 652.784 > 650. The epic changes admission workspace leasing and adds 9 condition tests, not ACE page/pilot/run_test infrastructure, so it is not the cause. Proposed by phase sase-tk.4.
>
> **References:** file:explicit:d3b84d02765d1a348b5fc13e

> **+1** by `sase-tw.land--3` · 2026-08-26 02:34:58 EDT
> **Observed since:** 2026-08-26 02:33:37 EDT
>
> Independent reproduction while landing the implements-key sweep (plan 202608/implements_key_and_first_sweep.md). just check-full: full pytest passed (37186 passed, 11 skipped), then just test-cost failed only tools/check_test_cost_budgets: causes.ace_page_enter.cpu 739.891 > 737.500 hard tolerance. Immediate rerun of just test-cost alone on the same unchanged tree failed a different single hard cause instead: causes.subprocess_run.cpu 31.356 > 30.000 (25% tolerance on a 24.000 budget), with the same advisory causes.ace_page_enter/ace_settle_pilot/pilot_pause_delay/textual_app_run_test_enter overages recurring both times. The diff (artifact-link implements-key derivation, backfill sweep, agent-name registry reservation-cache fix) touches none of subprocess.run, ACE/Textual startup, or test-cost budgets, and different specific causes tripped across the two consecutive runs on an unchanged tree, matching this bead's contention/stale-budget pattern rather than a new regression.

> **+1** by `sase-tj.10.land--1` · 2026-08-26 08:03:39 EDT
> **Observed since:** 2026-08-26 07:52:27 EDT
>
> INDEPENDENT REPRODUCTION while landing epic sase-tj.10 (workspace sase_15, master e8de34fe0 plus two visual-test files, monitor fagm8a86y61q, 2026-08-26T11:31-11:51Z, 14 xdist workers). Every lint gate passed and the full cost lane itself passed (37186 passed, 13 skipped, 1077.21s); check-full exited 1 only in tools/check_test_cost_budgets. Recording /home/bryan/.sase/test-selection/gh_sase-org__sase/timings/cost/20260826T115138Z-1442629.json, all seven at the 25% cpu tolerance and all now HARD after the 2026-08-23 severity migration: collection_cpu_seconds/worker 34.185 vs 25.000 (31.250); total_file_cpu_seconds 2411.961 vs 1800.000 (2250.000); causes.ace_page_enter.cpu 856.941 vs 590.000 (737.500); causes.ace_settle_pilot.cpu 364.920 vs 290.000 (362.500); causes.pilot_pause_delay.cpu 320.716 vs 250.000 (312.500); causes.subprocess_run.cpu 32.157 vs 24.000 (30.000); causes.textual_app_run_test_enter.cpu 690.454 vs 520.000 (650.000).
>
> NEW SIGNAL FOR WHOEVER RECALIBRATES -- the CPU family is drifting too, and the drift is now mostly tree-attributable rather than contention. Note #8 concluded that only the wall-derived keys flap with host load; that no longer holds, because the 2026-08-23 migration made the CPU keys hard and they are the ones failing. All 8 recordings in the cost store, against the 737.5s ace_page_enter.cpu allowance: 20260825T164929Z 812.1 FAIL, 20260825T182809Z 776.7 FAIL, 20260825T195807Z 797.9 FAIL, 20260825T234131Z 809.0 FAIL, 20260826T053600Z 750.8 FAIL, 20260826T060802Z 739.9 FAIL, 20260826T063255Z 724.2 pass, this run 856.9 FAIL. Seven of eight breach it, including two recordings taken before epic sase-tj.10's first commit existed. total_file_cpu_seconds likewise breached at 2569.9 and 2531.1 on pre-epic trees against a 2250 allowance. The budgets were derived on 2026-08-23 from 36,199-36,323-node runs; the suite is 37,198 nodes now.
>
> CAUSAL SHARE MEASURED, NOT GUESSED: epic sase-tj.10 accounts for part of this run's peak and the recalibration should price it in rather than treat it as noise. Interleaved A/B on a fixed 6-file, 118-test subset (116 ace_page_enter calls in every run, 14 workers, recorded into a scratch SASE_TEST_COST_DIR with SASE_TEST_SELECTION_HEALTH_DISABLED=1 so neither the shared cost store nor the selection-health store was polluted), toggling only the fixed_descriptor('agents') line that commit e8de34fe0 added to _fast_artifacts_subtabs in src/sase/ace/testing/_startup.py: with the pane 1.0450 and 1.0783 cpu-seconds per page enter, without it 0.9615 and 0.9665, i.e. +8.7% and +11.6%, with textual_app_run_test_enter moving +9.9% and +12.9%. Extrapolated to the lane's 665 page enters and 3590 app enters that is roughly +70s and +58s, ~130 of this run's CPU-seconds. It is the intended cost of putting a sixth Artifacts pane in the shared fast-startup inventory, so a recalibrated ace_page_enter.cpu limit needs headroom for it; the rest of the gap to the nearest pre-phase-3 recording (724.2 -> 856.9) is contention, corroborated by collection_cpu_seconds/worker jumping 21.7 -> 34.2 and collection wall hitting 138.7s against a 60s budget, neither of which a startup-inventory change can touch. Method note: this A/B is cheap and repeatable and would let a recalibration separate real growth from host load per cause. I did not raise any limit.

> **+1** by `0e6--2` · 2026-08-26 09:44:35 EDT
> **Observed since:** 2026-08-26 09:40:36 EDT
>
> Independent corroboration from plan:202608/ci_green_repair.md verification on 2026-08-26. just check-full on a test-only diff (fixes to tests/test_pooled_alias_single_consumption.py, tests/fakey/test_provider_drain_e2e.py, tests/ace/tui/visual/test_ace_png_snapshots_artifacts_agents.py, tests/ace/tui/test_artifacts_scaffold.py, plus six artifacts_agents_* PNG goldens; zero new tests, zero new AcePage/App.run_test/yaml_load call sites) passed all 37,199 tests (0 failed) then failed only in tools/check_test_cost_budgets: total_file_cpu_seconds 2340.654 vs 1800.000+25% (2250.000); causes.ace_page_enter.cpu 811.682 vs 590.000+25% (737.500); causes.pilot_pause_delay.cpu 319.808 vs 250.000+25% (312.500); causes.textual_app_run_test_enter.cpu 664.799 vs 520.000+25% (650.000); causes.yaml_load.cpu 23.250 vs 18.000+25% (22.500). Matches the note-preceding-this corroboration's diagnosis (tree-attributable drift from the sixth Artifacts pane in the fast-startup inventory plus host contention, not test-count growth from this diff) -- this diff's own touched tests are 9 fixed assertions/stubs across 3 files, nowhere near the suite-wide causes that are breaching. Checked master's most recent completed CI run (32959217774, commit e8de34fe0c52, the test(3.13)/just-test-cost job): it failed at the pytest stage (4 failed tests) before ever reaching the budget-check step, so CI itself has not exercised this gate to completion recently either. Not fixing here: plan:202608/ci_green_repair.md is scoped to the three deterministic clusters only and explicitly excludes perf/budget retuning; all three of its clusters are fixed and independently verified in CI-like conditions.

> **+1** by `0e8--2` · 2026-08-26 10:51:50 EDT
> **Observed since:** 2026-08-26 10:33:28 EDT
>
> Independent reproduction while verifying plan:202608/session_scoped_tab_memory.md on 2026-08-26. Monitored check-full run 5g13jzgamp9d passed every lint/SASE/committed-plan gate and the full pytest cost lane itself (37199 passed / 12 skipped), then failed only tools/check_test_cost_budgets. Cost record 20260826T143243Z-3726157.json exceeded hard CPU budgets: total_file_cpu_seconds 2384.633 > 2250.000 tolerated, ace_page_enter.cpu 823.368 > 737.500, parser_create.cpu 42.337 > 41.250, subprocess_run.cpu 32.803 > 30.000, textual_app_run_test_enter.cpu 695.307 > 650.000, yaml_load.cpu 22.634 > 22.500. Recent retained cost recordings from earlier the same day already exceeded or hovered at these limits with 37196-37198 nodes before this Admin Center diff; this run had only 37210 nodes and the implementation added only a few focused Admin Center tests, so this corroborates the standing cost-budget drift rather than a regression from session-scoped tab memory.
>
> **References:** file:explicit:dd04080e6454849285653bef

> **+1** by `sase-ud.13.1.2--1` · 2026-08-27 10:37:39 EDT
> **Observed since:** 2026-08-27 10:34:18 EDT
>
> Independent reproduction while landing bead sase-ud.13.1.2 (gate_shell_handoff flag removal). Monitored run xasvz10d4p5m: just check-full-equivalent lane (just test-cost && check_test_cost_budgets --report-advisories && selection-health) passed the full pytest run itself (37786 passed / 13 skipped, 0 failed) then failed only tools/check_test_cost_budgets. Cost record 20260827T143206Z-3630772.json exceeded hard CPU budgets: total_file_cpu_seconds 2764.765 > 2500.000 tolerated, causes.ace_page_enter.cpu 983.904 > 862.500, causes.ace_settle_pilot.cpu 417.769 > 375.000, causes.pilot_pause_delay.cpu 383.671 > 337.500, causes.textual_app_run_test_enter.cpu 795.385 > 712.500. This diff's own production changes are net deletions only (268 lines removed, 6 added across feature_flags/registry.py, plan_gate.py, llm_provider/_plan_utils.py, main/plan_approve_handler.py, question_shell/__init__.py, question_shell/followup.py, user_question_actions.py -- removing a retired flag enum member and dead gate-shell code paths, no new computation) and its only touched ACE TUI test files are 4 files with 23 net changed lines (test_agent_notification_status_overrides.py, test_notification_gate_actions.py, test_notification_gate_pane.py, test_notification_plan_gate.py). Node count (37798) and ace_page_enter call count (663, well under the 840 hard count_limit) are both in the normal range, so this is a per-call CPU cost increase, not test-count growth from this diff. Corroborates the standing cost-budget drift, not a regression introduced by this bead.

> **+1** by `sase-uk.land--1` · 2026-08-27 10:48:48 EDT
> **Observed since:** 2026-08-27 10:44:53 EDT
>
> Reproduced during the sase-uk land gate (proc 4xgnw748w08k, `just check-full` on master
> + 6 uncommitted pager-land files, 2026-08-27T14:20-14:44Z, host athena). check-full died
> at exactly this gate and never reached `selection-health --fail-on-new-flake`, which is
> the interaction the existing bead:sase-u7 link predicts. Everything else was green:
> 37802 passed / 13 skipped, and every ruff/mypy/flags/pyscripts/test-waits/changelog/
> terminology/symvision/toobig/validate/committed-plans gate passed.
>
> Recording 20260827T144306Z-3969588.json, hard failures:
>   total_file_cpu_seconds           2799.3  vs 2000 +25% (2500)
>   causes.ace_page_enter.cpu         975.7  vs  690 +25% (862.5)
>   causes.ace_settle_pilot.cpu       411.4  vs  300 +25% (375)
>   causes.pilot_pause_delay.cpu      374.4  vs  270 +25% (337.5)
>   causes.textual_app_run_test_enter 810.0  vs  570 +25% (712.5)
>
> NEW DIAGNOSTIC EVIDENCE — this is a stale-baseline/host problem, not a suite that got
> more expensive. All 8 retained cost recordings on athena are from 2026-08-27 and I ran
> `tools/check_test_cost_budgets --recording` against each. Seven of eight breach the hard
> total, across at least four different trees and several different agents:
>
>   01:21Z  37485 nodes  cpu 2664   (+ subprocess_run and yaml_load also hard-red)
>   01:27Z  37473 nodes  cpu 2640
>   02:08Z  37473 nodes  cpu 2529
>   02:55Z  37473 nodes  cpu 2429   (only passing run, and only barely)
>   13:14Z  37729 nodes  cpu 2806   (+ subprocess_run hard-red)
>   14:18Z  37818 nodes  cpu 2796
>   14:32Z  37798 nodes  cpu 2765
>   14:44Z  37814 nodes  cpu 2799   <- the sase-uk land run above
>
> Two things follow. (1) The failure is not attributable to any one tree: the 01:21Z run
> predates nine of the sase-uk epic's commits and was already red on the same five hard
> keys, and the 14:18Z and 14:32Z runs — other agents, without this land's working-tree
> changes — post *higher* ace_page_enter.cpu (979.6 and 983.9) than the run that was
> blamed here (975.7). (2) The suite is not doing more work: every invocation count is
> comfortably under its hard count_limit and is flat all day — ace_page_enter 663-666
> across all eight recordings, textual_app_run_test_enter 3602-3634 — while node count
> moved only +0.9% (37473 -> 37814). What changed is CPU *per invocation*: 937.0s/666 =
> 1.407 s/enter at 01:21Z against 975.7s/663 = 1.472 s/enter at 14:44Z, both far above a
> 690s limit set for the same ~665 enters.
>
> So the contention-stability assumption behind `cpu_enforce: "hard"` does not hold on
> this host under concurrent full-suite load — note that 14:18Z, 14:32Z and 14:44Z are
> three overlapping full-lane runs inside 27 minutes. The 2026-08-26 recalibration
> (c8e4016c7) sampled 37,196-37,263-node runs and set total_file_cpu_seconds 2000; today's
> quiet-band floor is already 2429. Whoever works this should either re-derive the hard
> CPU limits from a genuinely quiet-host sample per the budget file's own `--suggest`
> provenance rule, or treat per-cause CPU the way 2026-08-23 already treated wall and
> demote it toward advisory, because as committed the gate reports a regression on trees
> that introduced none.
>
> Not raising any budget from this land: the budget file's own note forbids raising a
> limit to hide a one-off, and this is not this epic's regression to recalibrate.

> **+1** by `0fi--1` · 2026-08-28 11:30:59 EDT
> **Observed since:** 2026-08-28 11:20:02 EDT
>
> Independent reproduction on 2026-08-28 while landing tale plan 202608/gate_shell_reclaim_chop_contract.md. Monitor 8eh854drdf1j ran just check-full against an unmodified tree (the chop-contract implementation lived in a different workspace clone and was not present in the check-full cwd). Lint/SASE/committed-plans passed and the full pytest cost lane itself passed (dots through 37935 items); the run then failed only at tools/check_test_cost_budgets.
>
> Hard CPU overages in recording 20260828T151911Z-2982289.json:
> - collection_cpu_seconds (per worker): 70.823 > 28.000 +25% (35.000)
> - total_file_cpu_seconds: 2641.540 > 2100.000 +25% (2625.000)
> - causes.ace_page_enter.cpu: 903.080 > 720.000 +25% (900.000)
> - causes.ace_settle_pilot.cpu: 429.001 > 320.000 +25% (400.000)
> - causes.pilot_pause_delay.cpu: 387.086 > 290.000 +25% (362.500)
> - causes.subprocess_run.cpu: 34.910 > 27.000 +25% (33.750)
>
> This is not a regression from the tale: the check-full tree did not contain the reclaim chop changes. Corroborates standing cost-budget drift / host contention (sase-j0), not a new suite-cost cause in this diff. Not raising budgets here.
>
> **References:** file:explicit:b47db5b2a65af5d4f19c6d5f

> **+1** by `g--3` · 2026-09-04 15:10:08 EDT
> **Observed since:** 2026-09-04 15:03:20 EDT
>
> Landing the Gemini 3.8 Flash Antigravity catalog change (adds gemini-3.8-flash-* to src/sase/llm_provider/agy.py, updates the shipped @xsmall alias default in model_alias_defaults.yml from gemini-3.7-flash-high to gemini-3.8-flash-high, plus docs/llms.md and tests), 'just check-full' timed out twice in a row on workspace sase_13 while landing an otherwise clean, lint-passing diff: first attempt killed by signal 15 after 45m, retry with a 90m budget also killed by signal 15. Both times every stage up through 'committed plans' (fmt, all lint gates, SASE validation) passed; only the test-cost stage never completed. Host load average was 16.9-21.8 on a 16-core box with 7+ other agents running concurrently, several also running their own check/check-full lanes -- consistent with this task's tracked root cause (concurrent-agent machine contention on this shared host) rather than a regression caused by this diff. Unlike the budget-overrun symptom already on this bead, my case never reached a test-cost report at all (hard timeout mid-stage), so the contention was apparently severe enough to prevent completion, not just blow the recorded budgets. The owner elected via gate to skip check-full for this landing (scoped 'just check' was already green) rather than retry a third time.
>
> **References:** file:explicit:dd04080e6454849285653bef

## References

- file:explicit:5ea079395bf711ce2dd71f71
- file:explicit:4b47674d950e36f81477c605
- file:explicit:5b725c054e750c3bdbd36c57
- file:explicit:bfd8e739aa810bf321521c79
- file:explicit:ee4c1587e447fe70c3d1064d
- file:explicit:9e25b6d98a26d6cd11af9e95
- file:explicit:f4d9d5d28fd264fd142831ca
- file:explicit:1ad8388625f2a55b59f0d503
- file:explicit:33f68d0b76ea30d046ed2223
- file:explicit:071ec20374b7036a7814e11f
- file:explicit:f1f7af7283734f11589594cf
- file:explicit:af69032c96f53541e8cf80a8
- file:explicit:342a77a05e34eeb27e418041
- file:explicit:d018ed725069a325d084c5eb
- file:explicit:85ed476655eb5f13cce87115
- file:explicit:06a3385747fca927f51b198b
- file:explicit:d3b84d02765d1a348b5fc13e
- file:explicit:dd04080e6454849285653bef
- file:explicit:b47db5b2a65af5d4f19c6d5f

## Lineage

```mermaid
flowchart TD
    n0["sase-j0: just check-full is red on master: every suite-cost summary budget and two ACE/Textual cause budgets are exceeded [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-j0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-j0.md) | [sase-j0](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c8e4016`](https://github.com/sase-org/sase/commit/c8e4016c7c5e169b77fd4bfadd9170e71c2a1ca2) | fix(test-cost): recalibrate suite-cost budgets against real recorded history | [sase-j0](README.md) | 2026-08-10 14:58:48 EDT |
| sase | [`9cb81b3`](https://github.com/sase-org/sase/commit/9cb81b3b0dde3af6c4bd66260e9d382785feec65) | feat(test-cost): add width-invariant worker-RSS summary keys | [sase-j0](README.md) | 2026-08-11 12:39:33 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cld][1] | research: top-corroborated task repeatedly excluded from backlog epics as in_progress | 1 |
| read-by | [agent:research.3a.cld][2] | Final validation of a top-10 ranked task bead before writing the research report | 1 |
| read-by | [agent:research.3a.gem][3] | Inspect scope and conflicts for research recommendation | 1 |
| read-by | [agent:research.3a.grk][4] | Need live epic scopes and high-impact candidate task details to rank work without colliding with in-flight epics | 2 |
| read-by | [agent:research.3a.mus][5] | top-10 prioritization research | 1 |
| read-by | [agent:research.3u.grk][6] | timing single-bead audited read vs full-store replay | 3 |
| read-by | [agent:research.4a.grk][7] | Need live next-ten/release epic scopes and whether prior picks are already owned | 2 |
| read-by | [agent:research.4a.mus][8] | research next-7 ranking: check-full red scope | 1 |
| read-by | [agent:research.q.cld][9] | Check prerequisite/status for E6-E8 re-evaluation | 1 |
| read-by | [agent:sase-1d5.4--1][10] | check if just check red tracks validator failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3u.grk/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cld/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1d5.4.md

<!-- sase:referenced-by:end -->
