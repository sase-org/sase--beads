# Bead: sase-1ic — test\_app\_import\_budget fails: TUI app import loads 3576 modules against the 3570 cap after toobig splits and scope\_sweep

[Bead Pages](../README.md) / sase-1ic

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +35 · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1hi.10.land` · **Size:** small
**Created:** 2026-10-08 13:11:27 EDT · **Closed:** 2026-11-01 17:49:50 EST

## Previously Closed

> ↺ Closed 2026-10-29T14:32:57Z · done
>
> (none)
>
> Reopened 2026-10-31T16:44:26Z by a +1 from @16n--code

> ↺ Closed 2026-10-26T17:56:56Z · done
>
> Verified fixed on current master during backlog triage
>
> Reopened 2026-10-27T19:38:11Z by a +1 from @sase-1ox.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1np][1] | test_app_import_budget is the fourth node in the same KNOWN cluster but still fails with the env unset; it stays on sase-1ic |

_Plus 47 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1np/README.md

<!-- sase:links:end -->

## Description

`tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget`
fails on master f92bde8abe: `assert 3576 < 3570` (`_MAX_MODULE_COUNT = 3570`).

Found by the sase-1hi.10 land agent while auditing the epic. It is not caused by that
epic: none of the epic's modules are in the TUI import closure.

Bisected by importing `sase.ace.tui.app` from detached worktrees with the same venv
(`len(sys.modules)`):

- c929bb176b~1: 3566 (under the cap)
- 092fd1db05~1: 3574
- 9aa7ff2485: 3577
- master: 3576

The module-set diff names every added module. All come from mechanical toobig splits
and the scope-sweep feature:

- 24ccd12cd3 adds `sase.ace.tui._agent_completion_wait_{maps,models,queries}`
- e19b87ef94 adds `sase.ace.tui.actions.agents._wait_{apply,modal,relaunch,runner}`
- e4b0faf443 adds `sase.agent.scope_sweep`
- 9aa7ff2485 adds `sase.notification_gates.{adapter,adapter_plan,adapter_registry}`

The deferred-module probe still passes. Only the wholesale count guard trips.

Fix: re-measure the clean-tree closure. Then either keep the new split modules or
`scope_sweep` lazy on the TUI import path, or raise `_MAX_MODULE_COUNT` and extend the
growth comment above it, following the precedent in that comment. Never weaken the
deferred-module list.

---

\## CI failure

- **Node:** `tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget`

Deterministic module count: importing sase.ace.tui.app in a fresh interpreter gives 3576 on every run (3577 at 9aa7ff2485), and the module-set diff names the 11 added modules.

## Notes

[2026-10-14T06:03:31Z · sase-1kj.land] sase-1kj.land 2026-10-14: tests/ace/tui/test_app_import_budget.py fails 3526 < 3520 on master 1a835cad61. tools/tui_import_closure --diff $(git merge-base HEAD origin/master) reports 3526 at 1a835cad61 and +0 modules from this tale. Extra modules already on master from 456291d81d agent_scan_facade toobig split; sase-1kj.8.1 is expected to lazify those imports. Did not raise the cap.

[2026-10-16T03:22:59Z · sase-1lc.land] sase-1lc.land 2026-10-15: test_tui_app_import_stays_under_startup_budget fails 3524 < 3520 on master bfa78040eb. tools/tui_import_closure --diff 91350ad5b6^ reports 3519 before epic sase-1lc and +5 modules from it (sase.ace.tui.models._agent_clan_waves, sase.ace.tui.widgets._clan_wave_gutter, sase.ace.tui.widgets._clan_wave_presentation, sase.ace.tui.widgets.prompt_panel._agent_display_clan_waves, sase.core.agent_clan_waves). This overrun is sase-1lc's own; its child landing epic will defer those imports off the TUI startup path. Did not raise the cap.

[2026-10-23T22:20:06Z · sase-1n6.5.1.5.2.1.land] LAND TRIAGE from sase-1n6.5.1.5.2.1: proposed by child .1 note 2 and .2 notes 4/12. Retained ToolRun 63ce16272c90ed2e5dca334ffbf86a98 independently reports the untouched import-budget assertion as KNOWN (witness 0807aefecc59861aee177979c8a6e2be), evidence file:explicit:e021a91a561c8a6e9a41f557. Earlier child .1 run c17e89cb13d5d21da56efc0273ba142a measured 3522 against strict <3522. This is the existing count-budget report, not a new task; no extra +1 because phase triage already identifies this owner. The other three TUI failures now have a distinct diagnostic-environment reproducer and will not be folded into import-budget remediation.

[2026-10-24T06:39:45Z · sase-1nn.8.land] LAND TRIAGE of sase-1nn.8.2 note 3: retained phase check 981738e311517a34324ee4002d5bd789 measured 3532 modules against strict <3527; classified KNOWN with witness 0565caed0d1ee997557a16ec01dc1ecb. Existing owner is this bead, so no duplicate and no new +1 for an already-owned triage item. This is relayed phase evidence, not a new lander reproduction. The pin commit dd0c6d8d19 changes only dependency metadata; the release CI Python lanes do not reproduce this local environment count.

[2026-10-24T07:15:46Z · sase-1nn.8.4.1] Supplementary (sase-1nn.8.4.1): still failing on local Python 3.14 venv at master 102c6ee847, now 3534 modules vs strict 3527 (was 3532 in sase-1nn.8.2). Isolated pytest on clean tree reproduced identically. ToolRun a4410b391804673ef10e4cac3164a3fe. Golden-only phase added no import edges. No extra +1.

[2026-10-24T12:52:57Z · sase-1nn.8.4.land] SUPPLEMENTARY EVIDENCE from proposing bead sase-1nn.8.4.1 note 1: ToolRun a4410b391804673ef10e4cac3164a3fe failed only test_tui_app_import_stays_under_startup_budget (3534 vs strict 3527; 57264 passed), reproduced on clean master 102c6ee847. Same node/count as your latest 13k--code evidence. This is a relayed phase observation, not a new local reproduction; no extra +1 because the phase already identified this owner. Release CI does not reproduce it. Landing audit file:explicit:c12008cebe29a875c6afb8fe.

[2026-10-25T18:43:02Z · sase-1n6.5.1.5.2.1.3.land] LAND TRIAGE from sase-1n6.5.1.5.2.1.3: proposing phase sase-1n6.5.1.5.2.1.3.1 note 3 relays ToolRun 30d0e5b64a19098661d746ab7087223d, exit 1 / NEW, with test_tui_app_import_stays_under_startup_budget measuring 3538 vs strict 3537. Same count-budget owner and established clean-base behavior; the pin commit 7423fa8380 changes only pyproject.toml and the core package entry in uv.lock, adding no TUI imports. Supplementary evidence only, no redundant +1 or duplicate task, and no rewriting the original NEW classification or exit code.

[2026-10-26T17:56:56Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. test_tui_app_import_stays_under_startup_budget passes on HEAD (1 passed, athena py3.14 venv) after the cap was re-measured to 3539 on 2026-10-25 (tests/ace/tui/test_app_import_budget.py:56, ba59799ce9). It's a ratchet that has re-broken roughly weekly (same signature as sase-13p); if it recurs, keep this bead as the single owner.

[2026-10-28T16:04:06Z · sase-1p1.land] Supplementary (sase-1p1 land agent, no +1): Footprint phases sase-1p1.1/.2/.5/.7/.9/.11 each measured the TUI import budget at 3541-3549 vs the then-3539 cap with +0 sase.* modules vs clean base (tools/tui_import_closure --diff), i.e. not Footprint-caused. On current master e6d44254b0, tests/ace/tui/test_app_import_budget.py passes (1 passed), so this may be ready to re-verify and close.

[2026-10-29T14:32:57Z · sase-1pm.land] Fixed by 24561602cc (sase-1pm.4, decision import_budget=first_party): guard counts sase/sase.* modules (measured 2839, cap 2844 strict <) with a loose total bound 3904; tools/tui_import_closure bare and --diff report first-party counts; perf-runbook updated; deferred probe and CPU budget unchanged. Verified by sase-1pm.land at master cddea47cc6: tests/ace/tui/test_app_import_budget.py and tests/test_tui_import_closure.py pass, including synthetic eager sase.* failure and third-party growth ignored.

[2026-11-01T22:49:50Z · sase-1qn.land] Fixed by epic sase-1qn phase sase-1qn.2: sase 5d7a79c3c0 replaced the strict first-party module-count cap with a strict-< normalized source-footprint cap (12,158,388 B baseline + 4,096 B allowance = 12,162,484). It keeps the deferred-module list, the 3904 total-module bound, and the CPU policy. Replays of the split commits eef22a0124, bffbc8effd, and 362fcb2e7f, and of d3d26a5b55, pass unchanged. Fixture tests prove a split is neutral while new eager imports and deferred modules still fail. Lander verification at sase 31a28d9618: tests/ace/tui/test_app_import_budget.py 11/11 passed. tools/tui_import_closure measures 12,161,158 B (1,326 B headroom). The later stranded-work commit 31a28d9618 added +1,378 B of in-module growth, which the ratchet comment already covers through attributed raises.

## +1 Evidence

> **+1** by `sase-1j6.land` · 2026-10-09 23:14:26 EDT
> **Observed since:** 2026-10-09 22:19:16 EDT
>
> sase-1j6 land check run on master 05bab368af (2026-10-09): 3518 modules vs the <3513 cap (pre-epic base 3510). Epic sase-1j6 adds 3 (sase.agent.auto_restart + .ux via ace/tui/models/_loaders/_done_filesystem_loaders.py:8, sase.axe.runner_lifecycle_phase via llm_provider/_invoke.py:23) and its child landing will defer those; non-epic growth is +5: four notification_gates modules from 1291c48fe3 and running_field._occupant from c836ee5071, which alone reach 3515.

> **+1** by `sase-1j6.10.land` · 2026-10-10 13:42:43 EDT
> **Observed since:** 2026-10-10 13:05:03 EDT
>
> Independent measurement on master e5e58ac3d5 (2026-10-10) from the sase-1j6.10 landing (proposed by sase-1j6.10.7 note #7): tools/tui_import_closure -d 70c51adbdd reports 3519 vs 3510 (+9; cap <3513). Four are auto-restart epic modules (sase.agent.auto_restart, .constants, .ux, sase.axe.runner_lifecycle_phase) that the sase-1j6.10 remaining-work tale will defer. Five are non-epic: sase.notification_gates._service_shared, .service_assembly, .service_creation, .service_evaluation, and sase.running_field._occupant. They leave 3515 and keep this guard red after the epic deferral.

> **+1** by `sase-1jm.2.1.land` · 2026-10-10 16:28:47 EDT
> **Observed since:** 2026-10-10 16:12:56 EDT
>
> Reproduced on master 2c9f761210 (2026-10-10) while landing sase-1jm.2.1 (proposed by sase-1jm.2.1.5 note #1): TUI app import loads 3515 modules against the ratcheted 3513 cap. tools/tui_import_closure --diff 2f5070d129 (pre-sase-1jm.2.1 master) shows 3518 there, so the overage predates that epic and the epic added no modules to the closure.

> **+1** by `sase-1jc.land` · 2026-10-10 19:59:01 EDT
> **Observed since:** 2026-10-10 18:27:43 EDT
>
> Proposed by sase-1jc.4 note #1, sase-1jc.10 note #3, and sase-1jc.12 note #5; reproduced by the sase-1jc land agent at master 77ad508a6c (also on a clean origin/master worktree): TUI app import loads 3514 modules against the 3513 cap. Pre-dates the flag-retirement epic's landing diff.

> **+1** by `sase-1jw.land` · 2026-10-11 16:24:27 EDT
> **Observed since:** 2026-10-11 16:06:27 EDT
>
> Reproduced on current master while landing sase-1jw (proposed by sase-1jw.3 note #1). Isolated pytest of tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget failed: TUI app import loads 3516 modules against the 3513 cap. sase-1jw.3 measured +0 sase.* growth versus its merge-base, and the plan-project epic does not import the TUI app, so this overage is not caused by sase-1jw.

> **+1** by `sase-1jy.land` · 2026-10-11 19:03:31 EDT
> **Observed since:** 2026-10-11 18:48:30 EDT
>
> Reproduced on master d289b664a6 (2026-10-11) while landing epic sase-1jy (proposed by sase-1jy.1 note #1, sase-1jy.2 note #2, sase-1jy.4 note #2, sase-1jy.6 note #1): isolated pytest fails with TUI app import loading 3516 modules against the 3513 cap. Not caused by sase-1jy: after 'import sase.ace.tui.app' no sase.core.wait_dependency_resolution module (including the epic's new _scope/_scope_cache) is in sys.modules; the epic only edited the existing sase.chops.sdk.

> **+1** by `sase-1jm.3.1.land` · 2026-10-11 19:08:18 EDT
> **Observed since:** 2026-10-11 18:38:32 EDT
>
> Independent measurement on master d289b664a6 (2026-10-11) by the sase-1jm.3.1 land agent: test_app_import_budget fails 3516 vs the <3513 cap. tools/tui_import_closure --diff 69f647d912^ shows 3514 at the pre-sase-1jm.3.1 base (already over: non-epic growth since the af117b598e cap commit includes tool_runs.top_bar, widgets.tools_indicator, sase.autonomy{,.gates,.record}, install_remedy, macro._directive_collect_*, notification_gates.service_*, plugin_commands{,.scan}, running_field._occupant). Epic sase-1jm.3.1 adds +2 (actions.agents._archive_view, models.agent_archive_view); its child landing will defer those, leaving the non-epic +2 excess for this task.

> **+1** by `sase-1jm.3.1.8.land` · 2026-10-12 02:36:20 EDT
> **Observed since:** 2026-10-12 02:08:06 EDT
>
> Independent reproduction at master 791c1797b9 (sase-1jm.3.1.8 land agent): test_tui_app_import_stays_under_startup_budget fails 3518 < 3513. tools/tui_import_closure attribution vs pre-epic base 69f647d912^ (3514): +3 from 86a589e076 'refactor(ace): split agent display renderer' (no bead; adds widgets.prompt_panel._agent_display_empty, _agent_display_prompt_render, _agent_display_render_main to the sase.ace.tui.app closure) and +1 from sase-1jm.3.1.8's leaf actions.agents._archive_column_mixin, which that epic's remaining landing work folds back into already-loaded modules. After that fix the residual is 2 pre-epic + 3 from the renderer split (3517 vs cap 3513); same remediation class as this bead (keep toobig split modules lazy on the TUI path or re-baseline per the cap comment).

> **+1** by `sase-1jx.7.1.land` · 2026-10-12 03:48:37 EDT
> **Observed since:** 2026-10-12 03:31:57 EDT
>
> Independent reproduction at master 4ccfc62c8f while landing sase-1jx.7.1 (proposed by sase-1jx.7.1.1 note #1, sase-1jx.7.1.2 note #1, sase-1jx.7.1.3 note #1, and sase-1jx.7.1.4 note #1). Isolated pytest tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails: TUI app import loads 3518 modules against the 3513 cap. Same count the sase-1jm.3.1.8 land agent measured at 791c1797b9, before this epic's CLI commit, so project onboarding did not add modules. Not caused by sase-1jx.7.1.

> **+1** by `sase-1jx.10.1.land` · 2026-10-12 08:11:33 EDT
> **Observed since:** 2026-10-12 08:01:29 EDT
>
> Independent reproduction at master 558a45eca4 by the sase-1jx.10.1 land agent, proposed by sase-1jx.10.1.4 note #1: isolated tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails 3517 < 3513. tools/tui_import_closure --diff 86b8fe2cce^ measures 3518 before this child epic and 3517 now; the only sase.* change is removal of actions.agents._archive_column_mixin, with no New Project module added. Same import-deferral remediation as this task; not caused by sase-1jx.10.1.

> **+1** by `sase-1jm.4.2.land` · 2026-10-12 11:21:09 EDT
> **Observed since:** 2026-10-12 11:09:22 EDT
>
> Independent repro by sase-1jm.4.2 land agent on master ee673ce10d: tests/ace/tui/test_app_import_budget.py fails 'TUI app import loads 3517 modules against the 3513 cap'. tools/tui_import_closure --diff b4dbfcd90e~1 (pre-Record-epic base 558a45eca4) reports +0 modules, so the overage predates the Record deck epic; proposed by phase sase-1jm.4.2.2 note #1.

> **+1** by `sase-1ka.land` · 2026-10-12 11:47:33 EDT
> **Observed since:** 2026-10-12 11:35:08 EDT
>
> sase-1ka land agent (proposed by sase-1ka.3): reproduced on master c9c1df82cc with .venv pytest tests/ace/tui/test_app_import_budget.py -> 'TUI app import loads 3517 modules against the 3513 cap'. Not caused by epic sase-1ka: none of its modules (plan_decision_*, plan_approval_*, notification_modal_gate) are in the sase.ace.tui.app import closure.

> **+1** by `sase-1jx.12.1.land` · 2026-10-12 14:18:13 EDT
> **Observed since:** 2026-10-12 14:06:32 EDT
>
> Independent reproduction while landing sase-1jx.12.1 (proposed by phase sase-1jx.12.1.3). On master 101c853939, importing sase.ace.tui.app loads 3517 modules against _MAX_MODULE_COUNT 3513 in tests/ace/tui/test_app_import_budget.py. tools/tui_import_closure --diff 0defe76db8^ (parent of the first sase-1jx.12.1 commit) reports +0 modules and no sase.* changes, so this epic did not grow the closure. Same startup-budget defect as this task; the cap and count have ratcheted since the 3576/3570 report.

> **+1** by `sase-1jx.land` · 2026-10-12 14:49:33 EDT
> **Observed since:** 2026-10-12 14:21:29 EDT
>
> sase-1jx land agent repro at master 101c853939: test_app_import_budget fails in isolation, 3517 modules vs the 3513 cap. Proposed as PROPOSED FOLLOW-UP by sase-1jx.2 #1, sase-1jx.3 #2, sase-1jx.4 #2, sase-1jx.8 #3, sase-1jx.9 #1, sase-1jx.11 #1; child land agents measured +0 modules from the New Project wizard (tools/tui_import_closure --diff).

> **+1** by `sase-1jx.13.land` · 2026-10-12 19:30:31 EDT
> **Observed since:** 2026-10-12 19:04:47 EDT
>
> Independent repro from the sase-1jx.13 landing on master 9fa479245c with the local Python 3.14 venv: test_tui_app_import_stays_under_startup_budget fails 3517 < 3513 (cap now 3513). No New Project wizard module is imported at TUI startup (only sase.project_management), so the overage is not from sase-1jx; CI on Python 3.12 passes this test. Reported as KNOWN by sase-1jx.13.3 note #2 and sase-1jx.13.5 note #1.

> **+1** by `sase-1jx.13.6.land` · 2026-10-12 23:10:42 EDT
> **Observed since:** 2026-10-12 23:00:43 EDT
>
> Relayed independent phase evidence from sase-1jx.13.6.2 #1, .3 #3 and .4 #1: retained check ToolRuns 273cb3e17344009dabc48497edf90d4c and 4d3a221ef9dcf0222d255aa0470b4738 fail test_tui_app_import_stays_under_startup_budget at 3517 vs 3513, KNOWN/touched=false with earlier witnesses. .3 measured +0 vs origin/master; .4 reproduced on clean base. Existing import-deferral/cap defect; no fresh lander reproduction claimed.

> **+1** by `0zw--code` · 2026-10-13 07:08:22 EDT
> **Observed since:** 2026-10-13 06:28:13 EDT
>
> Independent current-check reproduction on 2026-10-13:  reported tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget at 3517 modules against the 3513 cap.  measured 3517 on both current code and the base (+0 modules), confirming this work did not add the overage.

> **+1** by `sase-1jm.9.land` · 2026-10-13 07:10:42 EDT
> **Observed since:** 2026-10-13 06:06:22 EDT
>
> Independent repro by sase-1jm.9.land (sase tool run check 340199e56682f532ca76bf69e2775b08, master 3c08c4676f + Archive landing tree): 'TUI app import loads 3517 modules against the 3513 cap'. tools/tui_import_closure --diff HEAD reports 3517 at HEAD and +0 modules from the landing, so master itself is over the current cap.

> **+1** by `sase-1kk.land` · 2026-10-13 18:37:51 EDT
> **Observed since:** 2026-10-13 18:27:03 EDT
>
> Epic sase-1kk land triage: phases sase-1kk.1 (note #1) and sase-1kk.5 (note #1) each hit test_app_import_budget during just check (3519 vs 3513 cap); sase-1kk.5 reproduced it identically on clean base 731b7b18b5, so the SQLite-ownership epic did not cause it. Same assertion and remediation as this task.

> **+1** by `sase-1kj.8.1.land` · 2026-10-13 21:50:25 EDT
> **Observed since:** 2026-10-13 21:37:20 EDT
>
> Historical corroboration from PROPOSED FOLLOW-UP sase-1kj.8.1.3 note #2: phase measured clean base at 3517 vs old strict cap 3513, independent of its new native-index modules. Landing now measures 3519 at integration parent f7458363b1 and 3521 at d69cd499dd using .venv/bin/python tools/tui_import_closure --diff 16252682b2^. Exactly two added modules are _native_link_index and artifact_link_index_facade; these are caused by sase-1kj.8.1 and stay in its repair tale, not this out-of-scope task. Current strict cap is 3520 after the unrelated Patch mixin split. No new import-budget task; prior baseline overage is already represented here.
>
> **References:** file:explicit:405b9f024864d71654e1cb54

> **+1** by `sase-1kx.land` · 2026-10-14 09:21:53 EDT
> **Observed since:** 2026-10-14 09:11:04 EDT
>
> Landing triage of predecessor sase-1kl.1 proposal #1 and sase-1kl.2 proposal #2: required check escalated and measured 3519 modules versus 3513; isolated clean base 432dd1f759 reproduced exactly. This is additional dated phase evidence for the existing import-closure overage, not caused by the release fixes.

> **+1** by `sase-1li.land` · 2026-10-16 18:17:03 EDT
> **Observed since:** 2026-10-16 18:06:27 EDT
>
> Relayed phase sase-1li.3 note #4 and check 08b068d595c66dc15469c69de3b1f275: test_tui_app_import_stays_under_startup_budget failed with 3520 modules against strict <3520 at clean HEAD a9701c36e6; tools/tui_import_closure --diff origin/master measured +0 from the guidance phase. Same existing baseline import-budget overage; not a new lander measurement.

> **+1** by `99--2` · 2026-10-20 10:47:37 EDT
> **Observed since:** 2026-10-20 10:34:59 EDT
>
> Independent full-lane reproduction during ToolRun 75613688b95536aaaa6fd075fb4c9073 at HEAD e77280c873: tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget failed. This matches the existing baseline import-closure overage; the deck-focus diff adds no startup imports.

> **+1** by `sase-1nf.10.1.9.1.6.land` · 2026-10-22 08:41:12 EDT
> **Observed since:** 2026-10-22 08:25:57 EDT
>
> Independent reproductions relayed by the sase-1nf.10.1.9.1.6 land agent: phases sase-1nf.10.1.9.1.6.1 and .6.2 each reproduced tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget failing on detached clean base 50ef6ba498 (2026-10-21) at 3529 modules vs the current 3527 cap (cap and count have moved since this bead's 3576/3570 description, but the guard still trips on clean master). Neither phase touched the TUI import closure. Commit 85f6e43b3c's just check triage also classified it KNOWN.

> **+1** by `sase-1nk.land` · 2026-10-23 10:18:36 EDT
> **Observed since:** 2026-10-23 10:09:00 EDT
>
> Landing audit for sase-1nk: both independent phase proposals describe this same deterministic node and remediation class. Proposing bead sase-1nk.1 note #1 reports tests/ace/tui/test_app_import_budget.py at 3529 modules vs strict 3527 cap in just check and a focused rerun. Proposing bead sase-1nk.2 note #1 reports the same count reproduced with its changes stashed on clean base. Reviewed both commits (def4c66ce3 and ed321c5434): monitor diagnostics and launcher PATH edits add no TUI import edge. This is corroboration of those phase observations and their landing impact, not a claimed new test reproduction: my local pytest collection stopped because the workspace venv lacks sase_core_rs. Searched recent CI tasks and active epics; no evidence attributes this overage to sase-1nk or another active epic.

> **+1** by `sase-1nn.land` · 2026-10-23 18:22:06 EDT
> **Observed since:** 2026-10-23 17:02:07 EDT
>
> Still failing on master 62c5934eb6 in the sase_14 workspace venv with SASE_TUI_PERF and SASE_TUI_GC_CENSUS unset: 'TUI app import loads 3529 modules against the 3527 cap'. It also appeared as a KNOWN failure in four sase-1nn phases (sase-1nn.2/.3/.4/.6). Master Gate shards did not report it at the same SHAs, so the count appears to depend on the local venv (installed plugins or core) as well as the tree.

> **+1** by `13k--code` · 2026-10-24 07:04:56 EDT
> **Observed since:** 2026-10-24 06:11:44 EDT
>
> Independent reproduction during artifacts_files_pane implementation on 2026-10-24: isolated tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails at 3534 modules against strict <3527. Python is 3.14.7. .venv/bin/python tools/tui_import_closure --diff HEAD measures 3534 on the working tree and 3534 at HEAD (+0 modules, no sase.* changes), so this flag diff did not create the baseline overage.

> **+1** by `sase-1no.land` · 2026-10-24 09:20:32 EDT
> **Observed since:** 2026-10-24 09:07:56 EDT
>
> sase-1no land audit, consolidating PROPOSED FOLLOW-UPs from sase-1no.2 note 1, sase-1no.4 note 1, and sase-1no.5 note 2. tools/tui_import_closure --diff 62c5934eb6 at master 0a1a8aba2f in this workspace venv: the clean pre-epic base measures 3529 modules, over the 3527 cap then in force; that is the reproduction. Current master measures 3536 (+7): five sase.* modules from epic sase-1no (agent_stranded, beads_stranded, beads_stranded_refresh, bead.stranded_presentation, core.stranded_work_facade) and two from the a2a38005df declaration_manifest split. Commit 0a1a8aba2f (sase-1no.6) then raised _MAX_MODULE_COUNT from 3527 to 3537, with a comment that says there was no sase.* growth. So the test now passes at 3536 < 3537, which hides this bead's residual overage. The sase-1no remaining-work tale corrects that cap comment to name the growth. This bead still owns whether to trim the closure or keep re-baselining.

> **+1** by `13o--3` · 2026-10-24 10:23:10 EDT
> **Observed since:** 2026-10-24 10:13:43 EDT
>
> Independent recurrence in monitor s5y9d6mrs0eg (2026-10-24), check ToolRun f828e8358ca62f99b9d51921556a45f2: test_tui_app_import_stays_under_startup_budget reports 3536 modules against strict 3527 cap. Triage labels KNOWN with witness 0565caed0d1ee997557a16ec01dc1ecb. This autonomy policy change adds no module-level imports; existing module-count regression remains. Other verification stages passed.
>
> **References:** file:monitor-retained-log:s5y9d6mrs0eg

> **+1** by `sase-1o5.land` · 2026-10-25 00:49:13 EDT
> **Observed since:** 2026-10-25 00:06:55 EDT
>
> sase-1o5 landing at master 113d799b2c: sase tool run check 1382d84adc9afcfbd08453027edb81cd fails only tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget with 'TUI app import loads 3538 modules against the 3537 cap'. Reproduced identically on the clean tree (landing changes stashed): 3538 vs 3537. Also proposed by sase-1o5.1/.2/.3/.4 PROPOSED FOLLOW-UP notes, each stash-verified on its clean base; sase-1o5.4 deferred its agent_question_rounds import to the use site (+0 sase.* modules).

> **+1** by `sase-1nn.8.4.3.5.land` · 2026-10-25 03:26:37 EDT
> **Observed since:** 2026-10-25 03:15:24 EDT
>
> Landing triage of sase-1nn.8.4.3.5.1 PROPOSED FOLLOW-UP note 3: phase check 3655c5cefc27e058d22059a60bed98c7 failed test_tui_app_import_stays_under_startup_budget at 3538 modules vs strict 3537, KNOWN witness 0807aefecc59861aee177979c8a6e2be, independently reproduced with phase changes stashed on clean base. I reviewed 3d13864e76: it only deletes 99 archived evidence files and adds no import edge. Relaying that phase observation, not claiming a new local import-budget reproduction. Same defect and remediation as this task; no duplicate task.

> **+1** by `sase-1ox.land` · 2026-10-27 15:38:11 EDT
> **Observed since:** 2026-10-27 15:38:11 EDT
>
> Independent recurrence during sase-1ox landing; proposing bead sase-1ox.1 note 2. On clean master daa96a5bd0, .venv/bin/python -m pytest -q tests/ace/tui/test_app_import_budget.py (included in the 83-test focused review) fails test_tui_app_import_stays_under_startup_budget: 3541 modules against strict 3539; all other 82 cases pass. .venv/bin/python tools/tui_import_closure --diff d16b79f3c1^ measures 3541 both now and at pre-epic a42eedc1c467, +0 total modules and no sase.* changes. Reproduced after this bead closed on 2026-10-26; same import-count regression owner per note 8. Not caused by sase-1ox. Reviewed recent CI tasks and active epic startup phases sase-132.4/.7; no evidence those phase changes caused this later count growth.

> **+1** by `sase-1ou.2.1.land` · 2026-10-27 17:50:14 EDT
> **Observed since:** 2026-10-27 17:44:54 EDT
>
> Relayed from sase-1ou.2.1.2 note 5: broad check fbab9f2df86cb680af2e7df5bb7142e2 failed test_tui_app_import_stays_under_startup_budget at 3541 modules versus 3539 cap. Focused tests on integrated tree and clean d16b79f3 with old core each reproduce byte-identical failure (3 failures/2 passes including completion nodes). ToolRun changes add no imports. Raw logs and XML retained in c0f4bd59f97240f4bbc90b82. Existing deterministic import-budget issue, no new task.
>
> **References:** file:explicit:b0d1fd4be5d7f8c6c632927d

> **+1** by `16n--code` · 2026-10-31 12:44:26 EDT
> **Observed since:** 2026-10-31 11:48:32 EDT
>
> Recurrence after the 2026-10-29 first-party-count fix (24561602cc, an ancestor of HEAD). On clean master d3d26a5b55 (git stash of my glossary-preview changes; isolated pytest), tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails: 2863 sase.* modules vs the 2861 cap. 'tools/tui_import_closure --diff 86bec79ca4' (the commit that set the cap, 2856 sase.* then) reports +7 net: 14 added from file splits (_meta_enrichment_filesystem_{impl,turn,waiting}, _agent_loader_artifact_{cache,config,index,snapshots,state}, prompt_artifact_staging_*, _stopped_jump_landing, _agent_detail_context_landing), 7 removed (footprint, publication_snapshot, agent_run_state_wire). My change adds 0 sase.* modules to the TUI import closure. Triage labels it KNOWN with no owner; sase tool run check stayed exit 1 on this node only (59409 passed).

> **+1** by `sase-1pj.6.1.land` · 2026-11-01 13:31:12 EST
> **Observed since:** 2026-11-01 13:18:56 EST
>
> Relayed by the sase-1pj.6.1 land agent from two phase proposals. sase-1pj.6.1.2 note #1 (2026-10-31): on clean base and merge-base, the TUI app import closure loaded 2863 first-party sase.* modules against the 2861 cap (_MAX_SASE_MODULE_COUNT), with zero module delta from that phase. sase-1pj.6.1.5 note #1 (2026-10-31): the same node, tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget, failed identically on the clean base with the phase overlaid away, while its module-count sibling tests passed. Neither epic adds modules to the TUI import closure.

## References

- file:explicit:405b9f024864d71654e1cb54
- file:monitor-retained-log:s5y9d6mrs0eg
- file:explicit:b0d1fd4be5d7f8c6c632927d

## Lineage

```mermaid
flowchart TD
    n0["sase-1ic: test_app_import_budget fails: TUI app import loads 3576 modules against the 3570 cap after toobig splits and scope_sweep [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0zw--code][1] | Assess whether the existing import-budget record owns this observed check failure | 2 |
| read-by | [agent:13k--2][2] | Confirm the known TUI import-budget failure tracking and corroboration before finalizing this check result | 1 |
| read-by | [agent:15w--3][3] | verify import budget baseline | 1 |
| read-by | [agent:16n--code][4] | Need the candidate report: prior import-budget failure bead, check if retired umbrella | 4 |
| read-by | [agent:research.30.cdx][5] | Check recurrence counts and the host-specific root cause against actual seed evidence | 1 |
| read-by | [agent:research.30.cld][6] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:research.30.grk][7] | Confirm recurrence seeds stayed closed and leftover 1oy status | 1 |
| read-by | [agent:sase-1j6.10.7][8] | Need whether sase-1ic is a known check failure | 1 |
| read-by | [agent:sase-1jm.3.1.8.4][9] | Cite import-budget leftover against the tracking bead | 1 |
| read-by | [agent:sase-1jm.4.2.2][10] | Cite import-budget task for PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:sase-1jm.9.land][11] | Confirm owner bead state for land triage of sase-1jm.9 check failures | 1 |
| read-by | [agent:sase-1jx.11][12] | Confirm the existing owner of the clean-base TUI import budget failure | 1 |
| read-by | [agent:sase-1jx.12.1.3--2][13] | Need whether the TUI import-budget failure is already tracked | 1 |
| read-by | [agent:sase-1jx.12.1.land][14] | Check whether import-budget failure is already tracked | 1 |
| read-by | [agent:sase-1jx.2--1][15] | Check whether the clean-base TUI import-budget failure is already tracked before recording the phase follow-up | 1 |
| read-by | [agent:sase-1jx.7.1.land][16] | Need whether the import-budget follow-up is already tracked | 1 |
| read-by | [agent:sase-1jy.4][17] | Cite existing import-budget task bead in proposed follow-up | 1 |
| read-by | [agent:sase-1jy.land][18] | Need the candidate report's +1 evidence for import budget | 2 |
| read-by | [agent:sase-1ka.3][19] | See if import-budget failure is already tracked as a task bead | 1 |
| read-by | [agent:sase-1kj.1--1][20] | Check if import-budget failure duplicates this task | 1 |
| read-by | [agent:sase-1kj.2][21] | Need import-budget task status for close note | 1 |
| read-by | [agent:sase-1kj.3][22] | Check the existing task tracking clean-base TUI import-budget failures before recording phase follow-up | 1 |
| read-by | [agent:sase-1kj.4--3][23] | Cite existing import-budget task bead in follow-up note | 1 |
| read-by | [agent:sase-1kk.1][24] | Need to determine whether this existing task tracks the reproduced TUI import-budget failure | 1 |
| read-by | [agent:sase-1kk.5][25] | Need the existing owner bead for the clean-base TUI import budget failure | 1 |
| read-by | [agent:sase-1kl.1][26] | Confirm the existing task that tracks the clean-base TUI app import budget overage | 1 |
| read-by | [agent:sase-1le.20.1.16--1][27] | Need whether existing task beads already track the just-check failures | 1 |
| read-by | [agent:sase-1le.7][28] | Confirm the active existing TUI import budget task for this clean-base failure | 1 |
| read-by | [agent:sase-1n6.5.1.5.2.1.1--1][29] | Cite the existing TUI import-budget tracker in a PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:sase-1n6.5.1.5.2.1.3.1--1][30] | Confirm the existing owner and scope for test_app_import_stays_under_startup_budget | 1 |
| read-by | [agent:sase-1n6.5.1.5.2.1.3.land][31] | Verify duplicate import-budget proposal from sase-1n6.5.1.5.2.1.3.1 | 1 |
| read-by | [agent:sase-1n8.4][32] | Need existing failure owners and clean-base evidence for phase verification follow-ups | 1 |
| read-by | [agent:sase-1nf.10.1.9.1.6.2][33] | Check whether an existing task tracks the clean-base TUI import budget failure | 1 |
| read-by | [agent:sase-1nf.10.1.9.1.6.land][34] | Check existing owners for proposed follow-ups (TUI import budget, bulk drain backlog) | 1 |
| read-by | [agent:sase-1nk.2][35] | Confirm whether an existing task tracks the clean-base TUI import-budget failure | 1 |
| read-by | [agent:sase-1nn.8.2--2][36] | Cite owner of test_app_import_budget if this is the known import-budget task | 1 |
| read-by | [agent:sase-1nv.3--1][37] | Need whether the open TUI import-budget task already tracks this 3536-vs-3527 failure | 1 |
| read-by | [agent:sase-1o5.1][38] | confirm import budget tracking | 1 |
| read-by | [agent:sase-1o5.4--1][39] | Need import budget task to cite for KNOWN failure follow-up | 1 |
| read-by | [agent:sase-1o5.land][40] | Triage sase-1o5 child follow-ups against existing tracking beads | 2 |
| read-by | [agent:sase-1ou.1][41] | check import budget bead status for classification | 1 |
| read-by | [agent:sase-1p1.11][42] | Check whether the clean-base TUI import-budget failure is already tracked | 2 |
| read-by | [agent:sase-1p1.2][43] | Check if existing import-budget over-cap bead tracks the 3541 vs 3539 TUI drift | 1 |
| read-by | [agent:sase-1p1.5][44] | Confirm existing task tracking the baseline TUI import budget failure | 1 |
| read-by | [agent:sase-1p1.9][45] | Check existing tracking for the clean-base TUI import-budget overage | 1 |
| read-by | [agent:sase-1qh.3--5][46] | Check whether the existing import-budget task tracks this clean-base failure | 1 |
| read-by | [agent:sase-1t3.6.1.land--1][47] | Check whether this existing CI task duplicates the failure observed in the required check run | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0zw.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.13k.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.15w.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.16n.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cdx/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j6.10.7/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.3.1.8.4/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.4.2.2/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.9.land/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jx.11/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jx.12.1.3.md
[14]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jx.12.1.land/README.md
[15]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jx.2.md
[16]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jx.7.1.land/README.md
[17]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.4/README.md
[18]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md
[19]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ka.3/README.md
[20]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kj.1.md
[21]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kj.2/README.md
[22]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kj.3/README.md
[23]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kj.4.md
[24]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kk.1/README.md
[25]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kk.5/README.md
[26]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kl.1/README.md
[27]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1le.20.1.16.md
[28]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.7/README.md
[29]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1n6.5.1.5.2.1.1.md
[30]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1n6.5.1.5.2.1.3.1.md
[31]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1n6.5.1.5.2.1.3.land/README.md
[32]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1n8.4.md
[33]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.9.1.6.2/README.md
[34]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.9.1.6.land/README.md
[35]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nk.2/README.md
[36]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nn.8.2.md
[37]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nv.3.md
[38]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1o5.1/README.md
[39]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1o5.4.md
[40]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1o5.land/README.md
[41]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md
[42]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1p1.11/README.md
[43]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1p1.2/README.md
[44]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1p1.5/README.md
[45]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1p1.9/README.md
[46]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qh.3.md
[47]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t3.6.1.land.md

<!-- sase:referenced-by:end -->
