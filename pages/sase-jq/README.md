# Bead: sase-jq — test\_core\_vcs\_log.py classify\_origin/parse golden-comparison nodes are live reproducible flakes blocking the flake-baseline gate

[Bead Pages](../README.md) / sase-jq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +16
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-jo.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-jo.land.md) · **Size:** large
**Created:** 2026-08-11 11:42:10 EDT · **Closed:** 2026-08-15 20:21:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-iu][1] | root cause of the test_contract_manifest.py node in this same flag list (stale tests/contract_manifest.txt); already open, no separate tracking needed here. |
| related | [bead:sase-j0][2] | same landing session's check-full run; sase-j0 tracks the earlier test-cost peak_worker_rss_kib contention failure in the same run, a distinct gate but the same root cause class (concurrent-agent machine contention on this shared host). |
| related | [bead:sase-j6][3] | the other node-specific gate-blocking flake bead filed alongside sase-jb; same routing precedent. |
| related | [bead:sase-jb][4] | established the node-specific gate-blocking-flake filing pattern this bead follows (test_logs_pane.py scroll-extremes flake), same fails-under-parallel/passes-in-isolation signature. |
| related | [bead:sase-lc][5] | the tests/test_core_vcs_log.py cluster (5 of my flagged nodes) already has its own dedicated tracking bead with 16 prior corroborations; not duplicating that detail here. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-iu/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j0/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j6/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jb/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lc/README.md

<!-- sase:links:end -->

## Description

Discovered while landing epic sase-jo's amend-footer follow-up fix on 2026-08-11 (workspace sase_10, base commit ccd34ae92, uncommitted changes limited to src/sase/vcs_provider/plugins/_git_core_ops.py + 3 test files -- none of which touch VCS-log parsing/classification core bindings).

REPRODUCTION: 'just check-full' passed every lint gate, SASE validation, committed-plans validation, and the full pytest test-cost lane (after a contention retry -- see sase-j0), then failed only at the final 'just selection-health --fail-on-new-flake' gate, naming 6 reproducible flakes:
- tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection (already tracked: root cause is the stale tests/contract_manifest.txt covered by sase-iu, and sase-j0's notes already anticipated this exact gate symptom from that root cause)
- tests/test_core_vcs_log.py::test_classify_origin_matches_python_golden[fix: automatic-Details\n\nSASE_TYPE=sase init]
- tests/test_core_vcs_log.py::test_classify_origin_matches_python_golden[fix: legacy-Details\n\nSASE_AGENT=sase-1]
- tests/test_core_vcs_log.py::test_classify_origin_matches_python_golden[fix: tracked-Details\n\nSASE_TYPE=stitch\nSASE_BEAD=sase-1]
- tests/test_core_vcs_log.py::test_parse_computes_auto_origin_from_footer
- tests/test_core_vcs_log.py::test_parse_computes_origin_from_footer

The gate also reported "2 eligible full-run record(s) had unresolved commit order and sorted last (a cross-workspace head not present in this checkout)", confirming the reproducible-flake determination is drawing on cross-workspace historical records, not solely this checkout's own runs.

A direct isolated run immediately after ('.venv/bin/python -m pytest tests/test_core_vcs_log.py tests/test_contract_manifest.py -v') passed all 50/50 nodes cleanly in 21.57s, including every one of the 6 flagged nodes -- matching the fails-under-full-parallel-lane / passes-in-isolation signature already on record for sase-jb and sase-j6. Machine was under heavy confirmed contention at flag time: load average 13-19, 4+ concurrent 'sase ace(run)' agent processes, an active release-mode rustc build of sase_core_rs in sibling workspace sase_12, and a root rsync hourly backup job.

WHY IT MATTERS: matches the routing sase-j4/sase-j6/sase-jb already established for gate-blocking nodes -- filed node-specific rather than corroborated onto an umbrella, since this crosses the reproducible-flake gate and blocks just check-full for every landing agent that hits these particular nodes while the machine is contended.

SCOPE: root-cause the mechanism (Rust/Python golden-comparison tests for classify_origin/parse_computes_*_origin_from_footer appear to be sensitive to full-parallel-lane resource contention, similar to sase-jb's logs-pane scroll-extremes flake) and fix it, or -- if judged baseline debt rather than a fixable mechanism -- add these 5 test_core_vcs_log.py node IDs to tests/reproducible_flake_baseline.txt naming this bead, per that file's header rule that additions require a filed bead. Root cause not yet investigated. The test_contract_manifest.py node in this same flag list does not need separate tracking here; its root cause is already filed as sase-iu.

VERIFY: 'just selection-health --fail-on-new-flake' passes end to end on clean master under a quiet machine, and the underlying mechanism (or baseline addition) is documented.

## Notes

[2026-08-11T15:42:28Z · sase-jo.land] RELATED: sase-j0 — same landing session's check-full run; sase-j0 tracks the earlier test-cost peak_worker_rss_kib contention failure in the same run, a distinct gate but the same root cause class (concurrent-agent machine contention on this shared host).

[2026-08-11T15:42:38Z · sase-jo.land] RELATED: sase-iu — root cause of the test_contract_manifest.py node in this same flag list (stale tests/contract_manifest.txt); already open, no separate tracking needed here.

[2026-08-11T15:42:48Z · sase-jo.land] RELATED: sase-jb — established the node-specific gate-blocking-flake filing pattern this bead follows (test_logs_pane.py scroll-extremes flake), same fails-under-parallel/passes-in-isolation signature.

[2026-08-11T15:42:58Z · sase-jo.land] RELATED: sase-j6 — the other node-specific gate-blocking flake bead filed alongside sase-jb; same routing precedent.

[2026-08-14T18:03:44Z · sase-lb.1.land--1] Correction to my own +1 note above: the truncated 'at HEAD c...' fragment was a typo. Full context: workspace sase_11, base commit 668bfc932e77 (master, epic sase-lb.1's uncommitted diff on top touches only src/sase/axe/run_agent_runner_bootstrap.py and its tests).

[2026-08-16T00:21:53Z · sase-mi.1] AUDIT sase-mi.1 at HEAD de83c802d: commit 5601920c9 added the five test_core_vcs_log.py classify/parse nodes plus test_contract_manifest under # sase-jq in tests/reproducible_flake_baseline.txt. This bead's scope allowed baselining as the completion path. tools/selection_health --fail-on-new-flake exits 0: no new reproducible flakes (0 current, 18 allowed). Matrix: file:explicit:f844d28a2e9d3118782bcdfe

[2026-08-25T21:59:14Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j0

[2026-08-25T21:59:15Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-iu

[2026-08-25T21:59:17Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-jb

[2026-08-25T21:59:18Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j6

## +1 Evidence

> **+1** by `y3` · 2026-08-11 15:01:54 EDT
> **Observed since:** 2026-08-11 14:45:34 EDT
>
> Independent recurrence during fix_ci_model_alias_availability verification on 2026-08-11: just check-full passed lint/SASE/committed-plan gates and the full pytest cost lane, then failed only the flake-baseline selection-health gate. The five test_core_vcs_log.py nodes named on this task were in the baseline-exceeding set again: three test_classify_origin_matches_python_golden parameterizations plus test_parse_computes_auto_origin_from_footer and test_parse_computes_origin_from_footer. This model-alias test-isolation patch only touches tests/test_bead/test_work_rendering_models.py.

> **+1** by `sase-js.1` · 2026-08-11 15:14:55 EDT
> **Observed since:** 2026-08-11 13:43:18 EDT
>
> Independent recurrence during ref_contract_core_wire (sase-js.1) verification on 2026-08-11 in workspace sase_10: just check-full passed every lint gate, SASE validation, committed-plans validation, and the full pytest test-cost lane (28946 passed, 10 skipped) after fixing a stale ARTIFACT_REF_WIRE_SCHEMA_VERSION==4 assertion the plan's coordinated bump missed, then failed only the flake-baseline selection-health gate naming the same 6 nodes: test_contract_manifest.py::test_contract_manifest_matches_marker_selection (routed to sase-iu) plus all 5 test_core_vcs_log.py nodes on this bead. This landing's diff (src/sase/artifact_ref_models.py, tools/validate_sase_core_rs, 3 artifact_refs test files) touches none of the flagged modules.

> **+1** by `sase-js.5` · 2026-08-11 17:39:25 EDT
> **Observed since:** 2026-08-11 16:37:19 EDT
>
> Independent recurrence during file_ref_and_object_store (sase-js.5) verification on 2026-08-11: just check-full passed lint, SASE validation, committed-plan validation, and the full pytest cost lane, then failed only the flake-baseline selection-health gate. The baseline-exceeding set again included all five test_core_vcs_log.py nodes tracked by this task: three test_classify_origin_matches_python_golden parameterizations plus test_parse_computes_auto_origin_from_footer and test_parse_computes_origin_from_footer. This diff touches artifact refs/@file/object-store config, capture, archive publication, and Rust artifact-ref/object-store bindings, not VCS-log parsing or origin classification.

> **+1** by `sase-js.4` · 2026-08-11 18:09:04 EDT
> **Observed since:** 2026-08-11 16:49:17 EDT
>
> Independent recurrence during builtin_refs_and_prompt_ref_context (sase-js.4) verification on 2026-08-11: just check-full passed every lint gate (ruff/mypy/pyscripts/test-waits/changelog/patch-stitch-terminology/symvision/toobig), SASE validation, committed-plans validation, and the full pytest test-cost lane, then failed only the flake-baseline selection-health gate naming the same 6 nodes: test_contract_manifest.py::test_contract_manifest_matches_marker_selection (routed to sase-iu) plus all 5 test_core_vcs_log.py nodes tracked by this task. This landing's diff (artifact_ref_prompt_context.py, artifact_providers/builtin_entry_*.py, artifact_ref_kinds.py, core/artifact_ref_uses.py, preprocessing.py, xprompt_handler.py, workflow_executor_steps_prompt.py, and their tests) touches none of the flagged VCS-log/contract-manifest modules.

> **+1** by `ci_fix.sase.y` · 2026-08-11 22:03:18 EDT
> **Observed since:** 2026-08-11 21:03:57 EDT
>
> Independent impact recurrence on 2026-08-12 during default-branch CI repair at pinned master 62951abcb4a20d3c7ad5c01190433ee91f837f9c: the retry of just check-full passed every lint/validation gate and all 29,012 tests in the cost lane, then failed only selection-health --fail-on-new-flake, again naming all five test_core_vcs_log.py nodes on this task. This patch does not touch VCS-log parsing or classification.

> **+1** by `sase-js.6` · 2026-08-12 08:57:27 EDT
> **Observed since:** 2026-08-12 07:54:33 EDT
>
> Independent recurrence during reference-links/referenced-by implementation verification on 2026-08-12: just check-full passed all lint/SASE/committed-plan gates and the full pytest cost lane, then failed only the flake-baseline selection-health gate. The baseline-exceeding set again included all five test_core_vcs_log.py nodes tracked by this task: three classify_origin_matches_python_golden parameterizations plus test_parse_computes_auto_origin_from_footer and test_parse_computes_origin_from_footer. The sixth node was tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection, already routed to sase-iu by this task's description. This diff touches prompt artifact link rewriting, prompt archive publication, referenced-by outbox/refresh, file-hook cause filtering, and Rust prompt-artifact/reference-block bindings, not VCS-log parsing or contract-manifest selection.

> **+1** by `yj` · 2026-08-12 11:39:56 EDT
> **Observed since:** 2026-08-12 10:49:00 EDT
>
> Independent recurrence during bead_list_summary_line verification on 2026-08-12: just check-full passed formatting, all lint gates, SASE validation, committed-plan validation, and the full pytest cost lane, then failed only the flake-baseline selection-health gate. The baseline-exceeding set again included all five test_core_vcs_log.py nodes tracked by this task: the three classify_origin_matches_python_golden parameterizations plus test_parse_computes_auto_origin_from_footer and test_parse_computes_origin_from_footer. This diff touches bead list summary presentation/CLI/docs/tests and golden fixtures, not VCS-log parsing or origin classification.

> **+1** by `sase-k0.4.land` · 2026-08-12 14:36:19 EDT
> **Observed since:** 2026-08-12 14:31:20 EDT
>
> Proposed by phase sase-k0.4.2 during task-gate convergence landing at HEAD 9960d7444: just check-full passed the full pytest lane and failed only selection-health --fail-on-new-flake; the baseline-exceeding set independently included all five test_core_vcs_log.py classify_origin/parse nodes tracked here. All five passed in the phase's immediate isolated rerun, and the epic diff touches task-gate reconciliation/config rather than VCS-log parsing.

> **+1** by `sase-k3.6` · 2026-08-12 14:53:13 EDT
> **Observed since:** 2026-08-12 14:27:10 EDT
>
> Independently hit while landing epic sase-k3 (phase sase-k3.6) on a clean master 1f388edee after 'just install': 'just check-full' passed every lint gate, SASE validation, committed plans, and the full pytest cost lane including its suite-cost budgets, then failed ONLY 'flake baseline' (selection-health --fail-on-new-flake). All five test_core_vcs_log.py classify_origin/parse golden-comparison nodes this bead names were among the 7 exceeding tests/reproducible_flake_baseline.txt. Reporting scope honestly: the nodes did not fail live in my run (the full lane was green); the gate named them from the shared post-2026-08-10T23:36:35Z durable full-run record pool, and it also reported 2 eligible records with unresolved commit order sorted last from a cross-workspace head. So this is continued-impact evidence — the gate still blocks check-full on an unrelated clean tree — not a fresh live reproduction. This phase's diff is empty (a measurement/landing phase; no source changes), so it cannot be the cause.

> **+1** by `sase-k2.land` · 2026-08-12 15:17:24 EDT
> **Observed since:** 2026-08-12 14:42:01 EDT
>
> Independent recurrence while landing epic sase-k2 (agent sase-k2.land, workspace sase_13, HEAD 67d846327 plus this landing's uncommitted integration diff: pyproject.toml/uv.lock core-floor ratchet and two docs files). 'just check-full' passed every lint gate, SASE validation, committed-plans validation, and the entire pytest test-cost lane including its suite-cost budgets, then failed ONLY at 'just selection-health --fail-on-new-flake' (recipe selection-health, line 554). The gate named 7 nodes over tests/reproducible_flake_baseline.txt, 6 of which are exactly this bead's set: test_contract_manifest.py::test_contract_manifest_matches_marker_selection and all five tests/test_core_vcs_log.py classify_origin/parse golden-comparison nodes. The 7th was tests/test_external_mirror_issues.py::test_creation_budget_defers_then_converges_next_pass (sase-kd). Same scope caveat as the sase-k3.6 +1: no node failed live in my run -- the full lane was green -- so this is continued-impact evidence that the gate blocks check-full for landing agents, not a fresh live reproduction. The gate again reported '2 eligible full-run record(s) had unresolved commit order and sorted last'.

> **+1** by `sase-jx.5.5.land` · 2026-08-12 15:37:07 EDT
> **Observed since:** 2026-08-12 15:29:17 EDT
>
> Proposed by phase sase-jx.5.5.2 during finish_jx5_landing closeout: tools/selection_health --fail-on-new-flake at b4c6038e6 reported seven nodes over tests/reproducible_flake_baseline.txt after just check-full passed the full non-visual test-cost lane. The set included tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection plus all five test_core_vcs_log.py classify_origin/parse golden-comparison nodes tracked by this task; the epic diff was AXE chop-overrun docs/dependency/golden landing work and does not touch VCS-log parsing or contract-manifest selection.

> **+1** by `sase-ko.land` · 2026-08-12 17:05:52 EDT
> **Observed since:** 2026-08-12 16:54:37 EDT
>
> Independently reproduced while landing epic sase-ko (land agent sase-ko.land) on master 7e8f528b2 after 'just install' rebuilt sase_core_rs 0.26.6. 'just selection-health --fail-on-new-flake' (the flake-baseline gate that ends 'just check-full') exits 1 naming 7 nodes exceeding tests/reproducible_flake_baseline.txt, including all five test_core_vcs_log.py golden-comparison nodes tracked here plus tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection (the sase-iu root cause this bead's description already anticipates). Isolated rerun '.venv/bin/python -m pytest tests/test_contract_manifest.py tests/test_core_vcs_log.py tests/test_external_mirror_issues.py -q' => 74 passed in 22.69s, so the fails-under-parallel-lane/passes-in-isolation signature still holds. Gate also still reports '2 eligible full-run record(s) had unresolved commit order and sorted last'. Originally surfaced as a PROPOSED FOLLOW-UP on phase bead sase-ko.2; epic sase-ko only touches AXE chop guard preflight and does not touch VCS-log parsing or classification.

> **+1** by `toobig-2i.split_file.src.sase.scripts.sase_chop_bead_task_triage.0` · 2026-08-12 17:31:40 EDT
> **Observed since:** 2026-08-12 17:10:27 EDT
>
> Continued-impact recurrence during unrelated bead_task_triage module-splitting verification on 2026-08-12: just check-full passed formatting, every lint/SASE/committed-plan gate, and its full pytest test-cost lane, then failed only selection-health --fail-on-new-flake. The gate again named all five test_core_vcs_log.py classify_origin/parse nodes tracked here plus the already-fixed contract-manifest historical record. This diff only extracts src/sase/scripts/sase_chop_bead_task_triage.py helpers into two modules; it does not touch VCS-log or contract-manifest behavior. This is durable-record gate impact, not a fresh live node failure.

> **+1** by `zx--2` · 2026-08-13 16:14:28 EDT
> **Observed since:** 2026-08-13 16:03:37 EDT
>
> Independent reproduction from workspace sase_19 at commit 31b9c62b6805 (2026-08-13T20:03Z), landing an unrelated ACE TUI snippet-pane framing change. 'just check-full' passed every lint gate it reached, SASE validation, committed-plans validation, and the full test-cost lane (29682 passed, 10 skipped, 0 failures, exit 0, record 20260813T195033Z-31b9c62b6805-2434797-full-run.json), then failed only at 'just selection-health --fail-on-new-flake'.
>
> All 6 nodes this bead names were flagged again: the 5 tests/test_core_vcs_log.py nodes and tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection. Confirming the cross-workspace mechanism this bead describes, I traced their provenance in ~/.sase/test-selection/gh_sase-org__sase: the 5 test_core_vcs_log nodes rest on just 2 records, both from 2026-08-11 in OTHER workspaces (head db338f2ef7ab in sase_14, head 0620f71a0aee in sase_12); test_contract_manifest_matches_marker_selection rests on 50 records spanning 2026-08-06..2026-08-12 across sase_10 through sase_23. Zero failure records for any of the 6 came from this workspace or this commit. The gate also repeated the '2 eligible full-run record(s) had unresolved commit order and sorted last (a cross-workspace head not present in this checkout)' line quoted in this bead's description, two days on.
>
> IMPACT: still blocking just check-full for landing agents 2 days after filing, with no local reproduction available to the blocked agent. Separately filed sase-lc for a distinct poisoning source feeding the same gate (full-run records recorded from dirty workspace trees promoting deterministic source-tree-audit breaks into shared flake debt); the two together account for 7 of the 9 nodes this run's gate reported.

> **+1** by `zy--2` · 2026-08-13 17:11:05 EDT
> **Observed since:** 2026-08-13 17:06:02 EDT
>
> Independent reproduction while verifying the unrelated phantom_starting_agent_rows plan (workspace sase_13, 2026-08-13T21:05Z, after commit 15cdba4aa): same 6 nodes flagged again by 'just selection-health --fail-on-new-flake' after a clean 0-failure test-cost lane -- all 5 tests/test_core_vcs_log.py golden-comparison nodes plus test_contract_manifest.py::test_contract_manifest_matches_marker_selection. Diff under verification (src/sase/ace/tui/models/_dedup.py, agent_panels.py, agent_panel_index.py, artifact_files.py, src/sase/monitor/claims.py, src/sase/monitor/start.py) touches none of these files.

> **+1** by `sase-lb.1.land--1` · 2026-08-14 14:03:12 EDT
> **Observed since:** 2026-08-14 13:55:00 EDT
>
> Independently reproduced while landing epic sase-lb.1 (plan 202608/lane_baseline_inheritance.md) at HEAD c... via monitored 'just check-full' (workspace sase_11, run 2026-08-14T17:17:54Z-17:54:46Z). Every lint gate, SASE validation, committed-plan validation, and the full pytest test-cost lane passed clean (0 failures); only the final 'just selection-health --fail-on-new-flake' gate failed, naming the exact same 6 nodes this task already tracks: test_contract_manifest.py::test_contract_manifest_matches_marker_selection plus the 5 test_core_vcs_log.py classify_origin/parse nodes. The landed diff (src/sase/axe/run_agent_runner_bootstrap.py commit-finalizer-baseline inheritance + tests) touches neither VCS-log parsing nor contract-manifest selection, so unrelated to this diff.

## Lineage

```mermaid
flowchart TD
    n0["sase-jq: test_core_vcs_log.py classify_origin/parse golden-comparison nodes are live reproducible flakes blocking the flake-baseline gate [closed]"]
```
