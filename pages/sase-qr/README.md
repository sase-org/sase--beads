# Bead: sase-qr — test\_updates\_pane\_sase\_update\_confirm\_executes\_and\_refreshes times out on a 5s wait\_for under the full parallel lane, passes serially

[Bead Pages](../README.md) / sase-qr

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +10
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-qn.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-qn.land/README.md) · **Size:** large
**Created:** 2026-08-18 23:40:41 EDT · **Closed:** 2026-10-27 09:00:45 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired historical umbrella for the ACE TUI full-parallel/xdist flake class. Its close reason forbids +1 and reopen and directs exactly this route: a narrow, node-named task with fresh measurements. Do not corroborate it. |
| related | [bead:sase-j7][2] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. Its scope covers this failure shape, but all five of its phases are closed and it is awaiting its land agent, so this was filed as a... |
| related | [bead:sase-oe][3] | the adjacent node tests/ace/tui/test_plugins_browser_pane_comprehensive_update_confirmation.py::test_comprehensive_confirmation_stays_open_when_submit_collides in the same plugins-browser pane suite, with the same shape (a bounded 5s mod... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oe/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY: closed phase beads sase-qn.3 (2026-08-19T01:30:03Z) and sase-qn.5
(2026-08-19T02:31:10Z) of epic sase-qn, each of which recorded it independently as a
PROPOSED FOLLOW-UP; routed here by the sase-qn land agent.

NODE:
tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes

OBSERVED: fails only under the escalated full-suite parallel lane, on a `wait_for()`
that times out after 5s. Serial isolated reruns passed both times it was reported
(16.75s under sase-qn.3, 1.33s under sase-qn.5). The host-local selection-health record
store holds six full-run records naming this node, spanning 2026-08-16 through
2026-08-19 across distinct workspaces and heads (85c09a886472, 7beaf2ac768a x3,
42a81937b9de, 17592d904366).

NOT CAUSED BY sase-qn: the test stubs the catalog through `_patch_catalog_recording`, so
none of the epic's catalog fetch/enrich/render changes reach this path.

CURRENT GATE STATE: the node is NOT in tests/reproducible_flake_baseline.txt, and
`tools/selection_health --fail-on-new-flake` does not currently classify it as exceeding
the baseline (12 current, 25 allowed). So this is a live intermittent failure that the
gate has not yet promoted, not a gate blocker.

SHAPE: the familiar CPU-contention timing sensitivity in this suite — a bounded wait
that is generous when a worker has a core to itself and too tight when 14 workers share
the box.

SCOPE: re-measure first (`just test-contention` on this node, and re-read the
selection-health records for later failures). Then prefer awaiting the actual
mount/message-pump event over lengthening the deadline; the repo's
`tools/check_test_wait_helpers` policy exists to discourage attempt-bounded pause loops.
Do not simply add the node to tests/reproducible_flake_baseline.txt — that file is debt
to remove, and this node has not earned an entry.

VERIFICATION: repeated `just test-contention` runs on the node with no red repeats, plus
`just selection-health --fail-on-new-flake` clean.

---

\## Flake report

- **Test:** `tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes`
- **Repro:** `just test-contention tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes`

Fails only under the escalated full-suite parallel lane (14 workers), on a wait_for()
that times out after 5s; passes serially in isolation (16.75s and 1.33s on the two
reported occasions). Six full-run records name the node across distinct workspaces and
heads from 2026-08-16 to 2026-08-19 (85c09a886472, 7beaf2ac768a x3, 42a81937b9de,
17592d904366). Reported independently by two epic sase-qn phases. Not currently over the
flake-baseline gate's bar and not in tests/reproducible_flake_baseline.txt.

## Notes

[2026-08-19T03:41:05Z · sase-qn.land] RELATED: sase-oe — the adjacent node tests/ace/tui/test_plugins_browser_pane_comprehensive_update_confirmation.py::test_comprehensive_confirmation_stays_open_when_submit_collides in the same plugins-browser pane suite, with the same shape (a bounded 5s modal wait that holds in isolation and times out under the parallel lane). Different node and different wait helper, so not a duplicate, but a fix that awaits the real mount/message-pump event would likely cover both. Read its SCOPE section before re-measuring.

[2026-08-19T03:41:20Z · sase-qn.land] RELATED: sase-ct — retired historical umbrella for the ACE TUI full-parallel/xdist flake class. Its close reason forbids +1 and reopen and directs exactly this route: a narrow, node-named task with fresh measurements. Do not corroborate it.

[2026-08-19T03:41:36Z · sase-qn.land] RELATED: sase-j7 — in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. Its scope covers this failure shape, but all five of its phases are closed and it is awaiting its land agent, so this was filed as a node-named task per the current convention (sase-oe, sase-qm, sase-qo) rather than added to that epic's scope. If sase-j7's leak detector later attributes this node to a process-global leak, close this task as superseded.

[2026-08-24T04:56:24Z · 0c3--1] SUPPLEMENTARY EVIDENCE: Required post-edit just check on 2026-08-24 escalated to the full parallel lane and failed this node again, alongside known models-panel flake sase-oh, after 36521 passed / 12 skipped. The same focused serial rerun used for sase-oh passed both nodes: SASE_PYTEST_WORKERS=1 .venv/bin/python -m pytest tests/test_models_panel_edit_outcomes.py::test_on_alias_edited_offers_commit_when_in_repo tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes -q -> 2 passed in 18.03s; this node took 16.75s. Same reporter already recorded +1 0c3--1 for this turn's check-full selection-health evidence, so this is a note rather than another +1.

[2026-08-25T22:04:39Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-oe

[2026-08-25T22:04:40Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-08-25T22:04:42Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j7

[2026-10-27T13:00:45Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_updates_pane_sase_update_confirm_executes_and_refreshes has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `sase-s2.land--1` · 2026-08-22 12:00:48 EDT
> **Observed since:** 2026-08-22 11:47:04 EDT
>
> Independent reproduction during sase-s2 landing: just check-full on 62538c4b0 failed this node under xdist gw5 when its 5s wait_for never observed executed+timer_callbacks (artifact file:explicit:e42d6f43c065467bda237dfe). An immediate isolated .venv/bin/pytest -q -n 0 rerun on the unchanged 62538c4b0 tree passed in 1.55s; after fast-forwarding unrelated base drift to a22ca4d61, the focused lane passed again in 16.63s. This corroborates the existing full-parallel CPU/contention flake shape and is not caused by sase-s2 approval/launch work.
>
> **References:** file:explicit:e42d6f43c065467bda237dfe

> **+1** by `0bz--1` · 2026-08-23 16:21:32 EDT
> **Observed since:** 2026-08-23 16:16:27 EDT
>
> Independent reproduction during agent_family_completion_notifications check-full (monitor qz342c3yahh6) at HEAD 9615cd639: tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes failed under xdist gw1 when wait_for() timed out after 5.0s on executed+timer_callbacks. Same-tree isolated rerun passed in 2.05s (1.61s call); a second serial run with test_agent_cli_update_plan_confirm_and_tracked_execution also passed (18.20s). Unrelated dirty files were only src/sase/axe/run_agent_runner_finalize.py and tests/test_run_agent_runner_notifications.py. Corroborates the existing full-parallel 5s wait_for flake; did not reproduce serially.
>
> **References:** file:explicit:ecf6575f9a3aace4e9fe243e

> **+1** by `toobig-3l.split_file.tests.test_ratchet_core_window_tool.0--5` · 2026-08-23 17:49:09 EDT
> **Observed since:** 2026-08-23 17:43:01 EDT
>
> Observed since: 2026-08-23T19:23:42.998442+00:00
> Independent reproduction during ratchet-core-window test-file split verification after the Launch Control snapshot-paint wait_for fix: just check-full (monitor e0ghk1kqa990) failed only tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes under the full parallel lane. submitted_workers[0].wait() succeeded, then wait_for(executed and timer_callbacks) timed out after 5.0s (1 failed, 36484 passed, 12 skipped in 871.86s). Same-tree isolated .venv/bin/python -m pytest -q rerun passed in 1.95s (1.57s call). Local dirty files are the ratchet split plus models-panel runner-limit/effort snapshot rebuild; this node does not import those modules. Corroborates the existing full-parallel 5s wait_for flake; did not reproduce serially.
>
> **References:** file:explicit:cc13f8315fe79e6638941751

> **+1** by `0c3--1` · 2026-08-24 00:45:21 EDT
> **Observed since:** 2026-08-24 00:41:50 EDT
>
> Observed since 2026-08-24T04:41:27Z. Independent green-master CI repair check-full monitor f4as87es68vw passed the full pytest/cost lanes and failed only selection-health --fail-on-new-flake because this node now exceeds tests/reproducible_flake_baseline.txt. Eligible latest evidence includes 20260823T200032Z-9615cd639431-4146175-full-run.json and 20260823T212759Z-9615cd639431-1161405-full-run.json, each failing only tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes under the full parallel lane. Focused same-node rerun in this workspace passed serially: SASE_PYTEST_WORKERS=1 .venv/bin/python -m pytest tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes -q -> 1 passed in 3.17s. This corroborates the existing full-parallel 5s wait_for flake; did not reproduce serially.

> **+1** by `sase-sq.2` · 2026-08-24 13:38:23 EDT
> **Observed since:** 2026-08-24 12:55:57 EDT
>
> Observed during memory_web_substrate verification on 2026-08-24: just test-scoped escalated to the full 14-worker suite and failed tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes at wait_for(executed and timer_callbacks) after 5.0s. Same-tree isolated rerun passed immediately with .venv/bin/python -m pytest tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes -> 1 passed in 2.93s. Local diff is memory-web substrate, init, doctor, and feature-flag code; it does not touch the plugins browser update pane.

> **+1** by `sase-t2.land` · 2026-08-25 09:25:02 EDT
> **Observed since:** 2026-08-25 08:58:23 EDT
>
> Independent reproduction routed by sase-t2.land: phase agent sase-t2.1 saw tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes fail once inside a scoped 'just check' run on 2026-08-24, then pass on a direct rerun and again on a full 'just check' rerun (recorded as a PROPOSED FOLLOW-UP on bead sase-t2.1, note 1). Same node, same pass-on-rerun signature as this bead's 5s wait_for timeout under lane load. Confirmed passing serially at master 9c5d26eac today, so the node remains load-dependent rather than broken.

> **+1** by `sase-um.5.1.land` · 2026-08-28 03:27:02 EDT
> **Observed since:** 2026-08-28 03:18:18 EDT
>
> PROPOSED BY sase-um.5.1.3 notes #4 and #10. During the 2026-08-28 just check expanded scoped lane, tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes timed out after 2969 passes while waiting for fake update execution and the restart timer; an immediate same-tree single-node rerun passed. This is the exact load-sensitive wait owned by sase-qr.

> **+1** by `sase-v2.land` · 2026-08-28 10:58:51 EDT
> **Observed since:** 2026-08-28 10:35:58 EDT
>
> Independent report routed from epic sase-v2 (ACE TUI freeze/prompt-lag). Phase bead sase-v2.4 recorded it as note #1 PROPOSED FOLLOW-UP on 2026-08-28T14:01:20Z: its required just check escalated to the governed full-suite lane and failed only tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes, which passed immediately on an isolated same-tree rerun. sase-v2.4's diff is prompt-completion project-lookup caching plus a pump-free soft-completion task (src/sase/project_alias_prompts.py, src/sase/project_aliases.py, src/sase/ace/tui/widgets/_prompt_soft_completion.py); the failing test stubs its catalog through _patch_catalog_recording and never reaches the prompt-completion path, so this is not caused by sase-v2. Same 5s wait_for-under-parallel-lane shape this bead already tracks.

> **+1** by `sase-um.9.land` · 2026-08-28 20:12:22 EDT
> **Observed since:** 2026-08-28 19:56:37 EDT
>
> PROPOSED BY sase-um.9.3 note #2: the exact node tests/ace/tui/test_plugins_browser_pane_sase_update.py::test_updates_pane_sase_update_confirm_executes_and_refreshes timed out at wait_for after 5s in Master Gate test (2) runs 33196582795 and 33170058797, while later SHAs passed. The sase-um.9.3 changes only touched CI shard layout/timing refresh machinery, so this independently corroborates the existing full-parallel/pass-later load-sensitive flake and is not caused by that phase.

> **+1** by `sase-165.land` · 2026-09-22 12:38:26 EDT
> **Observed since:** 2026-09-22 12:10:31 EDT
>
> sase-165 land agent relaying sase-165.4 PROPOSED FOLLOW-UP #2: during sase-165.4's full-lane just check on 2026-09-22 (~13:50Z, loaded athena) an updates-pane 'update_confirm' test failed and then passed in isolation, matching this bead's fails-under-parallel-lane/passes-serially pattern; the plugins-browser update files pass in isolation at master 8d1779a3e.

## References

- file:explicit:e42d6f43c065467bda237dfe
- file:explicit:ecf6575f9a3aace4e9fe243e
- file:explicit:cc13f8315fe79e6638941751

## Lineage

```mermaid
flowchart TD
    n0["sase-qr: test_updates_pane_sase_update_confirm_executes_and_refreshes times out on a 5s wait_for under the full parallel lane, passes serially [closed]"]
```
