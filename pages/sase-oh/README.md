# Bead: sase-oh — test\_on\_alias\_edited\_offers\_commit\_when\_in\_repo exceeds the flake-baseline gate

[Bead Pages](../README.md) / sase-oh

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +10
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04l--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04l.md) · **Assignee:** `sase-oh` · **Size:** large
**Created:** 2026-08-17 09:28:01 EDT · **Closed:** 2026-10-27 09:03:24 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | in-progress process-global leak epic. This node is ACE ConfirmActionModal wait_for timing until a traceback says otherwise; do not treat it as a config-cache leak without evidence. |
| related | [bead:sase-mv][2] | sibling flake-baseline node from the same run (config-cache selector invalidation). Separate defect; process-global config cache, not Models-panel modal timing. |
| related | [bead:sase-n5][3] | another Models-panel full-lane flake (test_panel_mixed_bucket_sections_title_and_restore). Different node and assertion; do not merge without a shared traceback. |
| related | [bead:sase-ns.6.6.6][4] | in-progress epic clearing the two red verification gates; this node is now one of the live flake-baseline holdouts. |
| related | [bead:sase-ob][5] | sibling flake-baseline node named in the same 2026-08-17 selection-health run (fakey usage-limit ULP compare). Separate defect. |
| related | [bead:sase-si][6] | Both are Models-panel full-parallel/pass-isolation flakes; sase-oh covers alias edit commit-offer modal timing, while this task covers runner-limit footer/chooser state. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mv/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n5/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ns/sase-ns.6.6.6.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ob/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-si/README.md

<!-- sase:links:end -->

## Description

tests/test_models_panel_edit_outcomes.py::test_on_alias_edited_offers_commit_when_in_repo
is holding just selection-health --fail-on-new-flake red as a new reproducible flake
(records after 2026-08-15T17:22:27Z, at most 5 failures per run).

REPRODUCTION: just selection-health --fail-on-new-flake names this node alongside
sase-ob (fakey usage-limit ULP compare) and sase-mv (config-cache
test_selector_change_eventually_invalidates_merged_config). Host-local full-run
records that include this nodeid:

- 20260815T233355Z-7d7581a21cc7-137828-full-run.json (sase_11, cost, HEAD 7d7581a21,
  sole failure)
- 20260816T140637Z-78a9130f7536-939696-full-run.json (sase_15, cost, HEAD 78a9130f7,
  72-failure noisy run)
- 20260817T100828Z-cf7eeee03f6c-3358571-full-run.json (sase_18, fast, HEAD cf7eeee03,
  sole failure)

Two of the three records failed only this node, so it is not just a cascade victim.
A later just test-cost run on 2026-08-17 (monitor 9mp1g9hehqgv, 8 workers, 31946
passed / 10 skipped) passed the node, so it is intermittent under the full parallel
lane rather than a deterministic break.

The test pushes ModelsPanel, calls panel._on_alias_edited with a stub
AliasCommitOffer, then wait_for(ConfirmActionModal) and asserts the Commit & Push
copy. The store records only the nodeid, not the assertion; the likely shape is a
wait_for timeout or a missing modal under full-suite ACE/Textual load.

WHY IT MATTERS: after epic sase-ns.6.6 retired already-fixed baseline nodes, this
is a third live node (with sase-ob and sase-mv) keeping check-full's flake-baseline
gate red for every landing agent.

SCOPE: capture a failure traceback from a full-lane miss, then either isolate the
Models-panel commit-offer path from shared ACE/Textual state or harden the wait so
the modal assertion is not load-sensitive. Do not add the node to
tests/reproducible_flake_baseline.txt without a filed fix-or-retire decision.

Not a duplicate of sase-n5 (different models-panel node:
test_panel_mixed_bucket_sections_title_and_restore). sase-ct is a retired umbrella
and must not be +1'd. sase-j7 is the process-global leak epic; this node is ACE
modal timing until a traceback says otherwise.

Discovered while verifying monitor_node_under_starter; that tree does not touch
Models-panel edit outcomes.

## Notes

[2026-08-17T13:28:31Z · 04l--2] RELATED: sase-n5 — another Models-panel full-lane flake (test_panel_mixed_bucket_sections_title_and_restore). Different node and assertion; do not merge without a shared traceback.

[2026-08-17T13:28:48Z · 04l--2] RELATED: sase-ob — sibling flake-baseline node named in the same 2026-08-17 selection-health run (fakey usage-limit ULP compare). Separate defect.

[2026-08-17T13:29:11Z · 04l--2] RELATED: sase-mv — sibling flake-baseline node from the same run (config-cache selector invalidation). Separate defect; process-global config cache, not Models-panel modal timing.

[2026-08-17T13:29:27Z · 04l--2] RELATED: sase-j7 — in-progress process-global leak epic. This node is ACE ConfirmActionModal wait_for timing until a traceback says otherwise; do not treat it as a config-cache leak without evidence.

[2026-08-17T13:29:43Z · 04l--2] RELATED: sase-ns.6.6.6 — in-progress epic clearing the two red verification gates; this node is now one of the live flake-baseline holdouts.

[2026-08-17T20:11:29Z · sase-oc.land] CORROBORATION (forwarded by the sase-oc land agent, not an independent run): phase sase-oc.1 saw this node fail once inside its full just test-scoped run at 2026-08-17T14:00Z and pass cleanly in isolation, on a diff confined to src/sase/completion/** with no relation to the ACE models panel. Consistent with the parallel-load flake this bead already tracks.

[2026-08-25T22:02:45Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-n5

[2026-08-25T22:02:46Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ob

[2026-08-25T22:02:48Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-mv

[2026-08-25T22:02:50Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j7

[2026-08-25T22:02:51Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ns.6.6.6

[2026-08-26T01:44:32Z · sase-tw.land] SIGHTING (not a +1; no independent reproduction by this reporter): epic phase agent sase-tw.6 recorded this node as a PROPOSED FOLLOW-UP on 2026-08-25 at master 7015c7938 — failed only inside just check's escalated full parallel scoped lane and passed in isolation on the same unchanged tree, with a diff limited to src/sase/artifact_links/derive/ and a feature-flag registry entry. Routed here by the sase-tw land agent instead of a new task bead, since this bead already tracks the same node and is in progress. The sibling node from that same follow-up, tests/test_axe_process_start.py::test_ensure_recovers_unpublished_lock_holder_after_grace, is filed separately as sase-u2.

[2026-10-27T13:03:24Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_on_alias_edited_offers_commit_when_in_repo has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `sase-o9.land--1` · 2026-08-17 10:28:18 EDT
> **Observed since:** 2026-08-17 09:40:40 EDT
>
> Independently re-observed during epic sase-o9 landing at HEAD c715bacbc (2026-08-17), after the tree moved 6 commits past the description's evidence: just selection-health --fail-on-new-flake still names this node, now as one of only two baseline-exceeding flakes (the third, tests/test_config_cache.py::test_selector_change_eventually_invalidates_merged_config, is auto-excluded as no-longer-collectable since c715bacbc split that file). A fourth host-local record now carries the nodeid: 20260817T135250Z-15c6f89129db-3802987-full-run.json. The sase-o9 diff touches only Procs-pane/proc-observer/agent-jump code and docs, nothing in the Models panel. No new task created.

> **+1** by `sase-ns.6.6.6.land` · 2026-08-17 13:51:11 EDT
> **Observed since:** 2026-08-17 13:24:26 EDT
>
> Independent reproduction while landing epic sase-ns.6.6.6 on master 5e58fb1c8 (workspace sase_16, from-scratch just install). `just selection-health --fail-on-new-flake` exits 1 naming this node as the ONLY reproducible flake exceeding tests/reproducible_flake_baseline.txt, after that epic retired the config-cache class (# fixed-at: 2026-08-17T15:32:01Z) and 9f8db519c retired the fakey usage-limit node (# fixed-at: 2026-08-17T15:40:00Z). This node is now the sole holdout keeping the gate -- and therefore every just check-full -- red for everyone, which raises its impact considerably from when it was filed. Also corroborated independently by epic phase sase-ns.6.6.6.4, which observed it fail on a full-lane escalation while passing in isolation, under xdist file-scoped, and on an immediate rerun.

> **+1** by `sase-ng.1.land--1` · 2026-08-17 19:32:04 EDT
> **Observed since:** 2026-08-17 19:25:23 EDT
>
> Independent reproduction while landing epic sase-ng.1 at master c89e5bbeb (workspace sase_13). 'just selection-health --fail-on-new-flake' exits 1 naming this node; the only other two nodes it named (tests/test_force_reuse_launch_seam.py::test_plain_sase_run_without_request_sidecar_still_rejects_forced_reuse and ::test_sidecar_without_authorization_still_rejects_forced_reuse) are sase-ng.1's own pre-fix evidence, retired in this landing with a '# fixed-at: 2026-08-17T20:21:41Z' entry for 13e9ccbc9. That leaves this node again the sole live holdout keeping the flake-baseline gate -- and every just check-full -- red. No new evidence record beyond the four already listed here; the sase-ng.1 diff touches only ACE launch/cleanup proc submission and never the Models panel.

> **+1** by `05u` · 2026-08-18 08:03:59 EDT
> **Observed since:** 2026-08-18 07:43:54 EDT
>
> Independently reproduced on HEAD cbed33584 (master, clean tree) while implementing the approved grok usage-limit auto-disable tale. 'just test-scoped' (parallel lane) failed only this one node: tests/test_models_panel_edit_outcomes.py::test_on_alias_edited_offers_commit_when_in_repo, out of 33096 passed / 12 skipped. Reran the same node in isolation immediately after and it passed cleanly (1 passed in 2.65s), consistent with the intermittent-under-parallel-lane pattern already tracked here.

> **+1** by `05z--2` · 2026-08-18 09:37:01 EDT
> **Observed since:** 2026-08-18 09:34:42 EDT
>
> Reproduced under just check-full full-parallel lane in workspace sase_13 (2026-08-18, monitor zekexy4knqvt run); unrelated to the agent-role phase-label rename being landed.

> **+1** by `sase-r8.land` · 2026-08-20 09:29:10 EDT
> **Observed since:** 2026-08-20 09:20:05 EDT
>
> Proposed by epic phase sase-r8.6: its escalated full suite failed tests/test_models_panel_edit_outcomes.py::test_on_alias_edited_offers_commit_when_in_repo once with NoMatches for #confirm-btn on ConfirmActionModal; immediate serial rerun passed. The artifact-link diff did not touch Models-panel modal behavior. Landing audit after just install reran the exact node at HEAD 4687d3795 and it passed, confirming the tracked intermittent signature.

> **+1** by `toobig-3h.split_file.src.sase.finalizers.commit.0` · 2026-08-22 12:44:54 EDT
> **Observed since:** 2026-08-22 12:15:10 EDT
>
> Independent full-suite reproduction during commit.py module-split verification on 2026-08-22: tests/test_models_panel_edit_outcomes.py::test_on_alias_edited_offers_commit_when_in_repo failed in the 14-worker full lane, then passed immediately in a focused unchanged-tree rerun (1 passed). The refactor only reorganizes commit-finalizer modules.

> **+1** by `sase-s9.land` · 2026-08-23 12:24:05 EDT
> **Observed since:** 2026-08-23 11:51:03 EDT
>
> Independent reproduction while landing epic sase-s9 (land agent sase-s9.land), 2026-08-23. `just check` at master HEAD 062ae22c2 plus a 4-file landing diff (src/sase/ace/tui/_proc_query.py privatization, tests/ace/tui/test_proc_query.py, Justfile epic-symbol removal, src/sase/agent/wait_watch/_types.py) escalated to the full parallel lane and failed EXACTLY this node: 1 failed, 36432 passed, 12 skipped in 376.24s. Every lint gate (fmt, ruff, keep-sorted, mypy, symvision, toobig, flags, changelog, terminology) passed first. The node then passed immediately in isolation (.venv/bin/pytest <nodeid> -q -> 1 passed in 2.88s) and passed 3/3 consecutive runs of the whole module under xdist (-p xdist -n 4 -> 4 passed each time). My diff touches Procs query filtering, a wait_watch symbol rename, and the Justfile; it does not touch ModelsPanel, alias editing, ConfirmActionModal, or any commit-offer path. IMPACT: consistent with the bead's existing 'intermittent under the full parallel lane' characterization, and it still costs landing agents a full 6-minute check re-run.

> **+1** by `0c3--1` · 2026-08-24 00:56:22 EDT
> **Observed since:** 2026-08-24 00:41:50 EDT
>
> Observed since 2026-08-24T04:56:00Z. Required post-edit just check on the green-master CI repair tree escalated to the full parallel lane (core-identity-changed) and failed tests/test_models_panel_edit_outcomes.py::test_on_alias_edited_offers_commit_when_in_repo plus the already tracked sase-qr plugins-pane node after 36521 passed / 12 skipped. Immediate focused serial rerun passed: SASE_PYTEST_WORKERS=1 .venv/bin/python -m pytest tests/test_models_panel_edit_outcomes.py::test_on_alias_edited_offers_commit_when_in_repo tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes -q -> 2 passed in 18.03s; this models-panel node itself took 0.16s. Current diff is docs/tests/visual snapshots plus tests/reproducible_flake_baseline.txt, not ModelsPanel alias-edit code. Corroborates the existing full-parallel/pass-isolation flake.

> **+1** by `sase-ud.13.1.2--3` · 2026-08-27 11:16:23 EDT
> **Observed since:** 2026-08-27 11:12:25 EDT
>
> Independent reproduction during a conflict-repair turn resuming a paused interactive rebase (rebasing sase-ud.13.1.2's gate_shell_handoff flag removal onto master 00ff34acd, workspace sase_24, 2026-08-27). just check's full-lane escalation failed only this node with the tracked NoMatches on #confirm-btn inside ConfirmActionModal.on_mount; the rebased diff (feature-flag registry/schema, plan_gate, question_shell, gate_shell removal) never touches ModelsPanel, confirm_dialog.py, or confirm_action_modal.py. Reran the file alone (.venv/bin/python -m pytest tests/test_models_panel_edit_outcomes.py -x -q) and got 4/4 passed. A second full just check run on the same unchanged tree afterward (monitor mwjdmjfajm86) then passed cleanly end-to-end with no recurrence, including the escalated full suite. Consistent with the existing full-parallel/pass-isolation intermittent signature this bead already tracks.

## Lineage

```mermaid
flowchart TD
    n0["sase-oh: test_on_alias_edited_offers_commit_when_in_repo exceeds the flake-baseline gate [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-oh](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oh/README.md) | [sase-oh](README.md) | 0 |
