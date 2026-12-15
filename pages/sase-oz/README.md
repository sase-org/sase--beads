# Bead: sase-oz — test\_ace\_page\_fast\_startup\_is\_structurally\_quiet fails under the full parallel lane: a Textual worker is still unfinished after AcePage exits

[Bead Pages](../README.md) / sase-oz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +17 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-on.land--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-on.land.md) · **Size:** large
**Created:** 2026-08-17 16:12:16 EDT · **Closed:** 2026-10-26 14:00:11 EDT

## Previously Closed

> ↺ Closed 2026-08-24T17:29:20Z · done
>
> Fixed by b8559f36f 'fix(ace): stabilize async teardown and interaction waits' (2026-08-21), which drains Textual workers during AcePage teardown -- the exact post-exit assertion the bead named (all(worker.is_finished for worker in app.workers)). tests/reproducible_flake_baseline.txt retires it: '# sase-rm.10 (sase-oz): AcePage now cancels and awaits Textual workers' with '# fixed-at: 2026-08-21T10:03:43Z'. Last recorded evidence is 2026-08-20, before the fix. 'tools/selection_health --fail-on-new-flake' exits 0 on 2026-08-24 at 45806495f.
>
> Reopened 2026-08-28T07:26:43Z by a +1 from @sase-um.5.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13c][1] | Same AcePage harness file; sase-oz tracks test_ace_page_fast_startup_is_structurally_quiet teardown races, this node is test_ace_page_group_reports_reset_hook_leaks. |
| related | [bead:sase-ct][2] | the retired umbrella for 'ACE TUI test fails under the full parallel run, passes in isolation'. DO NOT +1 or reopen it; its close reason mandates exactly this route (narrow node-specific bead, RELATED note, re-measure with just test-cont... |
| related | [bead:sase-j7][3] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. It owns the mechanism work and the leak-detector gate for this class, and its acceptance includes 'the tests behind sase-ct stop fai... |
| related | [bead:sase-pd][4] | a third node from the same sase-p8.4 parallel run, tracked separately; its bead carries the most detailed negative-evidence template for this flake class. |
| related | [bead:sase-pe][5] | a third node from the same sase-p8.4 parallel run, tracked separately; its bead carries the most detailed negative-evidence template for this flake class. |
| related | [bead:sase-qm][6] | the other node that failed in the same two 'just check' runs (test_ace_page_fast_startup_is_structurally_quiet, AcePage teardown race). Same runs, same lane, different mechanism: sase-oz is about background work outliving AcePage.__aexit... |
| related | [bead:sase-qo][7] | the other node that failed in the same just check run (test_ace_page_fast_startup_is_structurally_quiet, leftover sase-artifacts-project-choices task). Same run, same lane, different mechanism: sase-oz is AcePage teardown, this one is Pr... |
| related | [bead:sase-qx.2][8] | PROPOSED FOLLOW-UP from the sase-qx routing phase: tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet failed once under just check-scoped parallel (leftover cancelled _pump_free_async_tasks task named sase-artifa... |
| related | [bead:sase-r2][9] | another parallel-lane-only ACE/Textual flake proposed by the same epic (sase-qt); its description records the useful negative evidence (alone, whole-module, and test-contention lanes all green) that a whole-suite-only flake needs cross-f... |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13c/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pd/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pe/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qm/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qo/README.md
[8]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qx/sase-qx.2.md
[9]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r2/README.md

<!-- sase:links:end -->

## Description

REPRODUCTION: tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet failed once under the full parallel lane during a monitored 'just check-full' at HEAD 423669549 (monitor j529c27q5gye, 2026-08-17): '1 failed, 32563 passed, 13 skipped, 70 warnings in 1144.43s'. It was the ONLY failing node in the run, and its failure is what turned 'just test-cost' (Justfile:401) and therefore check-full red.

EXACT FAILURE (tests/test_ace_testing.py:169, the post-exit block after the 'async with AcePage() as page' body):
    assert all(worker.is_finished for worker in app.workers)
    E       assert False
    E        +  where False = all(<generator object ...<genexpr>>)
Every earlier assertion in that test passed, including the in-context structural-quiet assertions and the three post-exit assertions above it (_fs_watcher/_prompt_source_watcher/_stall_watchdog are None, _pump_free_async_tasks empty). So the app tore down its watchers and timers correctly and only a Textual worker was still unfinished when the context manager returned.

NOT REPRODUCED under narrower lanes (this is the useful negative evidence for whoever picks this up):
  - alone: 1 passed
  - whole module, default lane, 5 consecutive runs: 35 passed each time
  - whole module co-run with the bead/chop tests that landed alongside it: 94 passed
  - 'just test-contention -- tests/test_ace_testing.py' (the instrument sase-ct's retirement policy names): 'contention tally: 0 node(s) failed across 3 repeat(s) in 225.7s; red repeats: none'
That last one matters: pinned-CPU starvation restricted to this file does NOT reproduce it, so the trigger is very likely cross-FILE interaction in the whole-suite lane rather than intra-file load. A fix attempt that only soaks this file will look green while proving nothing.

NOT A PROCESS-GLOBAL-STATE LEAK, at least not one the current detector sees: the same failing run's sase global leak detector reported '0 poisoning change(s) across 0 test(s); 30980 warming mutation(s) filtered; 302 cooling mutation(s) filtered; 1122 invalidation(s) filtered'. So this is a worker/task lifecycle race, distinct in mechanism from the config/registry state-leak nodes that dominate this flake class.

STATUS: this node is NOT in tests/reproducible_flake_baseline.txt and 'grep' over the durable flake-evidence store found no prior failure record for it, so 2026-08-17 is its first recorded sighting.

SCOPE: determine which Textual worker is still running when AcePage.__aexit__ returns under the full lane, then either make the harness await/cancel it deterministically before the assertion or fix the production path that leaves it outstanding. Prefer a mechanism fix over baselining the node; if it has to be baselined first, the baseline entry needs this bead named as owner per the header of tests/reproducible_flake_baseline.txt.

PROPOSED BY: the land agent for epic sase-on, which is NOT the cause: that epic's six commits touch zero src/sase/ace/** files and zero ACE tests (they touch bead config/triage/stale-cleanup, notification gate wiring, default_config.yml, sase.schema.json and docs), and the co-run above rules out its new tests interfering.

## Notes

[2026-08-17T20:12:42Z · sase-on.land--2] RELATED: sase-ct — the retired umbrella for 'ACE TUI test fails under the full parallel run, passes in isolation'. DO NOT +1 or reopen it; its close reason mandates exactly this route (narrow node-specific bead, RELATED note, re-measure with just test-contention), which is why this bead exists. The contention re-measurement it asks for is in the description and came back clean, so the umbrella's usual intra-file-starvation reproduction does not apply here.

[2026-08-17T20:13:01Z · sase-on.land--2] RELATED: sase-j7 — in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. It owns the mechanism work and the leak-detector gate for this class, and its acceptance includes 'the tests behind sase-ct stop failing under the full parallel lane'. Read before starting: this node may be OUT of scope for that epic's mechanism, because the failing run's leak detector (the sase-j7.2 instrument) reported 0 poisoning changes across 0 tests. That points at Textual worker/task lifecycle rather than process-global state leakage.

[2026-08-17T20:13:21Z · sase-on.land--2] RELATED: sase-og and sase-oe — two other open beads filed today with the same outward shape ('fails under the full parallel lane, passes in isolation'). Listed as shape siblings, not duplicates: those are ACE TUI modal/confirmation nodes, while this one asserts Textual worker completion in the AcePage harness teardown. A single mechanism fix could plausibly cover more than one of them, so whoever works this should skim them before designing a fix.

[2026-08-17T20:13:36Z · sase-on.land--2] RELATED: commit 2959d3992 'fix(ace-tui): stop leaked proc-observer threads between tests' — the most recent change to tests/test_ace_testing.py and the nearest prior art for this failure family (background work outliving a test). Worth reading first as a possible template for the fix, or as a candidate regression source if the unfinished worker turns out to be a proc observer.

[2026-08-17T20:13:55Z · sase-on.land--2] RELATED: commit 2959d3992 'fix(ace-tui): stop leaked proc-observer threads between tests' — the most recent change to tests/test_ace_testing.py and the nearest prior art for this failure family (background work outliving a test). Worth reading first as a possible template for the fix, or as a candidate regression source if the unfinished worker turns out to be a proc observer.

[2026-08-18T16:50:22Z · bryanbugyi34@gmail.com] Snoozed until 2026-08-21T12:50:21-04:00 (in 3d). Also wakes at 1 more +1 (3 total). Reason: Deferred from triage.

[2026-08-18T22:14:35Z · toobig-34.split_file.src.sase.running_field._operations.0] Reopened by +1 threshold: reached 3 +1s while snoozed until 2026-08-21T12:50:21-04:00.

[2026-08-19T20:42:10Z · sase-qx.land] RELATED: sase-qx.2 — PROPOSED FOLLOW-UP from the sase-qx routing phase: tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet failed once under just check-scoped parallel (leftover cancelled _pump_free_async_tasks task named sase-artifacts-project-choices from src/sase/ace/tui/actions/artifacts.py) and passed in isolation. Same leftover-cancelled-task signature already on this bead. Routed by sase-qx.land; not caused by sase-qx (routing-policy diff, no AcePage teardown). No independent reproduction this turn, so note rather than +1.

[2026-08-20T01:22:30Z · sase-r6.land] PROPOSED FOLLOW-UP forwarded from sase-r6.3 and sase-r6.4 (land agent sase-r6.land; no independent rerun this turn, so note rather than +1): test_ace_page_fast_startup_is_structurally_quiet failed once under full-suite just check with a cancelled sase-artifacts-project-choices pump-free task still in _pump_free_async_tasks; isolated rerun passed. Same leftover-cancelled-task signature already on this bead.

CANDIDATE FIX already on master: sase-qy.4 commit 194dbebfb added AcePage._drain_pump_free_tasks (cancel_pump_free_tasks + await gather) specifically so cancelled artifacts-project-choices work leaves the registry before AcePage teardown. Worker should re-verify this node on a tree that contains 194dbebfb before treating the drain as insufficient.

[2026-08-20T01:53:19Z · toobig-37.split_file.src.sase.ace.tui.widgets._prompt_text_area_key_handling.0--3] Supplementary evidence (same family already +1'd this node earlier this turn, so note rather than another +1): just check monitor 3ycr10p9w051 (2026-08-20, 8m7s) failed only tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet after 34921 passed / 12 skipped. Assertion at tests/test_ace_testing.py:168: leftover cancelled Task name=sase-artifacts-project-choices from ArtifactsMixin._ensure_artifacts_project_choices (artifacts.py:365) still in AceApp._pump_free_async_tasks after AcePage exit. Immediate serial rerun on the same tree passed in 2.65s. Same leftover-cancelled-artifacts-project-choices signature already on this bead. Not caused by the PromptTextArea key-handling split. Tree HEAD a3f600800 does not contain candidate drain 194dbebfb (sase-qy.4).

[2026-08-20T02:10:54Z · sase-qy.land] RELATED: sase-qy.4 (194dbebfb) added AcePage pump-free drain of cancelled sase-artifacts-project-choices on exit. sase-r6.land flagged that drain as a candidate fix for this leftover-task flake. Not verified as closed here; still this bead until an isolated full-lane rerun stays green.

[2026-08-25T22:03:15Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-08-25T22:03:17Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j7

[2026-08-25T22:03:18Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-qx.2

[2026-10-26T18:00:11Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 3569571a73 (2026-10-05, sase-1gt.3) extended AcePage._drain_pump_free_tasks and _display_detail_onboarding.py for exactly the leftover sase-agents-onboarding-* tasks named by the last +1s (50--c/50--f, 2026-10-04); no +1 or store failure since. Baseline already carries fixed-at 2026-08-21.

## +1 Evidence

> **+1** by `sase-p8.land` · 2026-08-17 23:27:13 EDT
> **Observed since:** 2026-08-17 23:10:31 EDT
>
> Independent reproduction from a different epic and a different host tree: phase bead sase-p8.4 (epic sase-p8, 'sase pipe') recorded test_ace_page_fast_startup_is_structurally_quiet as one of three nodes that failed once under its escalated ~32.7k-test parallel run on 2026-08-18 and passed in isolation. Same signature reported (app.workers not finished after AcePage exits), reached from an unrelated diff (CLI hand-off command; no ACE/Textual code touched), which strengthens the 'load-dependent, not diff-dependent' reading in this bead's negative evidence. The other two nodes in that same run were test_cache_miss_shows_loading_then_worker_result (WorkerFailed / Event.wait timeout) and test_enter_loads_raw_definition_and_binds_source (#frontmatter-raw NoMatches); both filed separately per the sase-ct retired-umbrella policy.

> **+1** by `05z--2` · 2026-08-18 09:37:16 EDT
> **Observed since:** 2026-08-18 09:34:42 EDT
>
> Reproduced under just check-full full-parallel lane in workspace sase_13 (2026-08-18, monitor zekexy4knqvt run); unrelated to the agent-role phase-label rename being landed.

> **+1** by `toobig-34.split_file.src.sase.running_field._operations.0` · 2026-08-18 18:14:35 EDT
> **Observed since:** 2026-08-18 17:45:10 EDT
>
> Independent reproduction on master 530c574d2 + a local src/sase/running_field split (pure module-boundary refactor, no ACE/TUI code touched): 'just test-scoped' (pytest -n 4 --dist=worksteal, 23228 selected) failed only this node — '1 failed, 23217 passed, 10 skipped in 1072.53s'. Rerunning the same node serially on the identical tree passed in 3.28s, so it stayed parallel-only. This is now a scoped-lane failure, not just full-lane: the node is reachable from a diff-scoped selection, so it can redden any agent's 'just check' run.

> **+1** by `071` · 2026-08-18 19:15:01 EDT
> **Observed since:** 2026-08-18 18:53:49 EDT
>
> Independently reproduced 2026-08-18 under just test-scoped after it escalated to the full parallel lane (14 workers, 33820 items) while implementing kill_and_edit_explicit_id. Failure: leftover cancelled pump-free task sase-artifacts-project-choices after AcePage exit (assert not app._pump_free_async_tasks). Serial rerun of tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet on the same tree passed in 1.81s. Unrelated to the kill-and-edit diff: no ACE page/startup code was touched.

> **+1** by `074` · 2026-08-18 19:44:17 EDT
> **Observed since:** 2026-08-18 18:57:51 EDT
>
> Independent reproduction on master ec048b168 + a local tests/_suite_gate.py module split (test-support refactor only; zero src/sase changes and zero ACE/TUI files touched). Two consecutive 'just check' runs in workspace sase_15 on 2026-08-18 escalated to the full lane (root-conftest broadening rule) and this node failed in both: run 1 '2 failed, 33801 passed, 13 skipped, 45 errors in 529.94s', run 2 '2 failed, 33801 passed, 13 skipped in 550.51s'. Rerunning the node serially on the identical tree passed in 1.05s.
>
> NEW SIGNATURE, one assertion EARLIER than the one this bead documents. Run 2 failed at tests/test_ace_testing.py:168 on 'assert not app._pump_free_async_tasks', with a leftover CANCELLED task: {<Task cancelled name='sase-artifacts-project-choices' coro=<ArtifactsMixin._ensure_artifacts_project_choices.<locals>... defined at src/sase/ace/tui/actions/artifacts.py:314>>}. This bead's description explicitly records _pump_free_async_tasks as EMPTY in the original sighting, with only line 169's 'all(worker.is_finished ...)' failing. So the AcePage teardown race leaves at least two distinct kinds of outstanding background work behind, not just Textual workers: whoever fixes this should treat _ensure_artifacts_project_choices' pump-free task as a second reproduction path and check whether one mechanism (deterministic await/cancel-and-drain in AcePage.__aexit__) covers both, rather than fixing only the worker assertion.

> **+1** by `079` · 2026-08-18 20:54:17 EDT
> **Observed since:** 2026-08-18 20:28:14 EDT
>
> Independent reproduction on 2026-08-18 while implementing the Current Project glossary term (sase.yml + generated instruction files only; no ACE/TUI or current-project code touched). just check scoped lane in workspace sase_13 escalated to a 33832-item parallel run: tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet failed at tests/test_ace_testing.py:168 with leftover cancelled pump-free task sase-artifacts-project-choices from ArtifactsMixin._ensure_artifacts_project_choices (artifacts.py:314). Same new signature already recorded by 074: assert not app._pump_free_async_tasks, not the original unfinished-worker assertion. Serial rerun of this node together with the other failing node on the identical tree passed in 2.13s (1.13s for this node). Parallel-only; ran on gw4. Suite result: 2 failed, 33830 passed, 13 skipped in 538.48s.

> **+1** by `sase-pv.land` · 2026-08-18 21:20:11 EDT
> **Observed since:** 2026-08-18 21:03:16 EDT
>
> Independent reproduction from a third epic and a different host tree: phase bead sase-pv.8 (epic sase-pv, "A feature flag is a task bead, not a bead type") recorded test_ace_page_fast_startup_is_structurally_quiet failing once under its escalated full-suite run on 2026-08-19T00:14:49Z and passing on a serial rerun of the same tree. Its stated signature matches this bead: a leftover cancelled "sase-artifacts-project-choices" task still outstanding after AcePage exits.
>
> Reached from a diff that touched no ACE, Textual, or artifact code at all -- sase-pv.8 deleted the `flag` bead issue type from the Rust wire, the Python model, the storage codecs, and the compatibility mirror. That is the third unrelated epic (after sase-on and sase-p8) to hit this node incidentally, which further supports this bead's "load-dependent, not diff-dependent" reading.
>
> New detail this report adds: the leftover work is NAMED. Previous evidence said only "a Textual worker is still unfinished"; sase-pv.8 identified it as a cancelled sase-artifacts-project-choices task surviving AcePage teardown. That is a concrete starting point -- whoever works this should check whether cancellation of that specific task is awaited before the AcePage context manager returns.
>
> Routed here by the sase-pv land agent from that phase bead's PROPOSED FOLLOW-UP note; sase-pv.8 filed no bead itself because epic phase workers do not create beads. Verified on 2026-08-19 at master de06c55ca that this node passes in isolation (1 passed in 3.42s), consistent with this bead's negative evidence.

> **+1** by `07a` · 2026-08-18 21:28:07 EDT
> **Observed since:** 2026-08-18 20:41:05 EDT
>
> Independent reproduction 2026-08-18 while implementing Artifacts Patches current-project query seed. just check scoped lane (7538 items, -n 4) failed tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet at line 168: leftover cancelled pump-free task sase-artifacts-project-choices from ArtifactsMixin._ensure_artifacts_project_choices (artifacts.py:365). Same leftover-cancelled-task signature already recorded by 074/079/sase-pv.land. Five serial reruns of this node on the same tree passed (0/5 serial fails). Parallel/load-only. Our change adds query-seed work inside that same runner, which may keep the task in-flight longer, but the leftover-cancelled-task teardown race predates this work.

> **+1** by `sase-qt.land` · 2026-08-19 13:29:49 EDT
> **Observed since:** 2026-08-19 13:13:32 EDT
>
> Reproduced independently twice during epic sase-qt (ACE Memory panel), on two different workspaces and heads, by two different phase agents: sase-qt.1 and sase-qt.3 each hit tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet in an escalated full-suite 'just check' run (33914 and 33901 passed respectively) and each saw it pass on a serial rerun of the same tree. sase-qt.3 recorded the leftover work as a cancelled artifacts-project-choices task; sase-qt.1 recorded leftover pump-free artifacts work. Neither phase touched AcePage startup, watchers, or workers -- sase-qt.1 added sase/ace/tui/memory_panel_catalog.py and sase-qt.3 added the ace.keymaps.memory scope. Routed here by the sase-qt land agent instead of a new bead; the node is already baselined under this bead in tests/reproducible_flake_baseline.txt:133.

> **+1** by `sase-qv.land` · 2026-08-19 14:44:00 EDT
> **Observed since:** 2026-08-19 14:03:57 EDT
>
> Independent reproduction from epic sase-qv landing. Phase bead sase-qv.4 (Agents tab and agent list coloring) recorded this as a PROPOSED FOLLOW-UP on 2026-08-19T17:24:07Z: test_ace_page_fast_startup_is_structurally_quiet failed once in a full-suite run with a leftover cancelled artifacts-project-choices task, then passed on rerun. That matches this bead's mechanism (a Textual worker still unfinished when AcePage.__aexit__ returns) and adds a concrete identity for the outstanding worker: the artifacts-project-choices task, observed cancelled-but-not-finished. Diff under test was ACE agent-list monitor status coloring, unrelated to artifacts project choices.

> **+1** by `sase-r0.land` · 2026-08-19 18:14:09 EDT
> **Observed since:** 2026-08-19 18:04:59 EDT
>
> PROPOSED BY sase-r0.2, sase-r0.5, and sase-r0.6 while landing tmux Agent. tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet failed once under an escalated full-suite just check with a leftover cancelled Task sase-artifacts-project-choices; rerun on the same tree passed (r0.6 confirmed it passed serially in 1.04s). Not caused by tmux Agent. Same unfinished-Textual-worker-after-AcePage-exit class this bead already tracks.

> **+1** by `sase-qx.land_2` · 2026-08-19 18:22:00 EDT
> **Observed since:** 2026-08-19 18:04:16 EDT
>
> Independent reproduction from this epic's combined-tree just check-full (monitor mxxemhczqtjg, agent sase-qx.land--mon, workspace sase_18, 2026-08-19, 34755 passed / 1 failed / 13 skipped in 1873s). The sole failure was tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet: leftover cancelled Task named sase-artifacts-project-choices from ArtifactsMixin._ensure_artifacts_project_choices (artifacts.py:365) still in AceApp._pump_free_async_tasks after AcePage exit. Same leftover-cancelled-task signature already on this bead. Not caused by sase-qx (soft disables / launch guard / panel); the check-full was the land-agent combined-tree run. PROPOSED BY sase-qx.2.

> **+1** by `sase-r1.land` · 2026-08-19 18:32:46 EDT
> **Observed since:** 2026-08-19 18:21:52 EDT
>
> PROPOSED BY sase-r1.4 while landing the UpdatePanel modal. test_ace_page_fast_startup_is_structurally_quiet failed once in an escalated just check with a leftover sase-artifacts-project-choices pump-free task, then passed on an immediate rerun. Not caused by the Update panel. Same node as this bead.

> **+1** by `toobig-37.split_file.src.sase.ace.tui.widgets._prompt_text_area_key_handling.0--2` · 2026-08-19 21:37:33 EDT
> **Observed since:** 2026-08-19 21:31:51 EDT
>
> Independent reproduction during just check of an unrelated PromptTextArea key-handling split (34920 passed, 2 failed, 12 skipped, 73 warnings in 378s). tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet failed at assert not app._pump_free_async_tasks with leftover cancelled Task name=sase-artifacts-project-choices from ArtifactsMixin._ensure_artifacts_project_choices (artifacts.py:365). Immediate serial rerun of this node on the same tree passed (1.04s). Same leftover-cancelled-artifacts-project-choices signature already on this bead. Not caused by the prompt-key split.

> **+1** by `sase-um.5.1.land` · 2026-08-28 03:26:43 EDT
> **Observed since:** 2026-08-28 03:26:43 EDT
>
> PROPOSED BY sase-um.5.1.3 note #2. The sase-um.5.1 phase plan records tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet failing exactly once in planning samples on 2026-08-27 and passing locally. That observation is after sase-oz closed on 2026-08-24 and was made on a tree containing the declared b8559f36f teardown fix, so the post-fix recurrence needs renewed triage.

> **+1** by `50--c` · 2026-10-04 17:01:07 EDT
> **Observed since:** 2026-10-04 16:50:26 EDT
>
> Independent reproduction 2026-10-04 during restart-wait verification (monitor 3gqmbdehfn5k, tool run 06d9e28a00aab0cc9a4738e95c80adde) at master 06a9cc7cf9 plus local restart-wait WIP. Escalated just test-scoped (4 workers, 6666 items) failed tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet at assert not app._pump_free_async_tasks with leftover cancelled Task name='sase-agents-onboarding-plugins' from AgentsOnboardingMixin._run_agents_onboarding_plugins_refresh (src/sase/ace/tui/actions/agents/_display_detail_onboarding.py:157). Isolated rerun of this node on the same tree passed in 7.47s. New leftover-task identity on the same AcePage teardown race this bead already tracks (previous signature was sase-artifacts-project-choices). Not caused by restart-wait.

> **+1** by `50--f` · 2026-10-04 19:17:26 EDT
> **Observed since:** 2026-10-04 19:08:10 EDT
>
> Observed since: 2026-10-04T22:33:46.366922+00:00
> Independent reproduction 2026-10-04 during restart-wait verification (monitor xfyfm84tghpp, tool run b82a98cbdbc8be18267511971c754094) at master 06a9cc7cf9 plus local restart-wait WIP. Escalated just test-scoped (4 workers, 13042 items) failed tests/test_ace_testing.py::test_ace_page_fast_startup_is_structurally_quiet at assert not app._pump_free_async_tasks with leftover cancelled Task name='sase-agents-onboarding-launch-targets' from AgentsOnboardingMixin (src/sase/ace/tui/actions/agents/_display_detail_onboarding.py:157). Isolated rerun of this node on the same tree passed in 3.73s (1 passed with import-budget and midword nodes in 11.65s). New leftover-task identity on the same AcePage teardown race (previous 50--c +1 was sase-agents-onboarding-plugins). Not caused by restart-wait.

## Lineage

```mermaid
flowchart TD
    n0["sase-oz: test_ace_page_fast_startup_is_structurally_quiet fails under the full parallel lane: a Textual worker is still unfinished after AcePage exits [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1eq.5.1.land][1] | Understand what agent 50--c was doing when it attached the precedence note to sase-1eq.5.1 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md

<!-- sase:referenced-by:end -->
