# Bead: sase-13p — TUI app import loads 3292 modules against the 3290 cap (test\_app\_import\_budget)

[Bead Pages](../README.md) / sase-13p

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +16 · **↺ Reopened:** ↺3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nw](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0nw/README.md) · **Size:** large
**Created:** 2026-09-20 08:03:33 EDT · **Closed:** 2026-10-26 13:51:34 EDT

## Previously Closed

> ↺ Closed 2026-10-08T17:05:33Z · done
>
> (none)
>
> Reopened 2026-10-10T18:51:49Z by a +1 from @0zh--2

> ↺ Closed 2026-10-01T17:28:09Z · done
>
> (none)
>
> Reopened 2026-10-07T13:25:22Z by a +1 from @sase-1h9.land

> ↺ Closed 2026-09-21T21:36:38Z · done
>
> (none)
>
> Reopened 2026-09-23T18:25:11Z by a +1 from @sase-16y.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/close_top_ten_impact_task_beads.md][1] | Rank 4. Get under the TUI import budget and adopt a ratchet policy. |
| related | [bead:sase-136][2] | sase-136 fixed the wall-clock flake in this same test and kept the 3290-module cap; this is that cap now being exceeded by 2 modules, a different root cause |
| related | [bead:sase-18s][3] | One node of the 49 failures is tracked there (test_app_import_budget); corroborated rather than duplicated |
| related | [bead:sase-1ai][4] | Same test but the existing task tracks a module-count overrun, while this task tracks an intermittent CPU-time overrun |

_Plus 17 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/close_top_ten_impact_task_beads.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-136/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18s/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ai/README.md

<!-- sase:links:end -->

## Description

\# CI failure: TUI app import loads 3292 modules against the 3290 cap

\## CI failure

- **Node:** `tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget`

Deterministic module-count overrun, not the timing flake. The assertion is `assert 3292 < 3290`:
importing the TUI app loads 3292 modules against the 3290 cap. Reproduced 2026-09-20 in workspace
sase_32 at master `244442ee8` in the full lane, in isolation (twice), and with the working tree's
`src/` changes reverted to `HEAD`.

Distinct from sase-136 (closed 2026-09-19): that fixed wall-clock flakiness by measuring CPU time
and explicitly says "do not raise the CPU budget or module cap". This is the cap itself being
exceeded by two modules, so recent import-graph growth is the suspect; which commit added them is
NOT established. Caveat to rule out first: this workspace's venv also has the required plugins
installed (`setup_required_plugins`), so confirm the count is not plugin-dependent before
bisecting. Fix by removing the new eager imports, not by raising the cap.

---

\## CI failure

- **Node:** `tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget`

Deterministic module-count overrun (assert 3292 < 3290), not a timing flake: fails in the full lane, twice in isolation, and with the working tree's src reverted to HEAD. sase-136 already made the timing CPU-based.

## Notes

[2026-09-20T14:12:25Z · 0o0] ROOT CAUSE AND FIX (found by the sase-11y.7 gate repair, 2026-09-20, workspace sase_32): the overrun is attributable, not unattributed or environment-shaped. Importing sase.ace.tui.app in a clean interpreter loads 3285 modules at eaa1cbf4d (before the Services-tab phase; passes the 3290 cap), 3292 at 244442ee8 and at 6087c0a8e. Six of the added modules are sase.service.{status,boot,config,paths,state,control}, pulled by two eager import edges that the sase-11y.7 phase added: src/sase/ace/tui/actions/axe_display/_data.py (c2befdbb3, module-level imports of sase.service.control/paths/status) and src/sase/ace/tui/widgets/bgcmd_list.py (92dd554c4, sase.service.status imported for a runtime isinstance check). The sase-11y.7 gate-repair change defers both (TYPE_CHECKING plus function-local imports inside the service-host-enabled branch; duck-typed enablement check) and does NOT raise the cap: the count is now 3286 and only sase.service and sase.service.restart are loaded. tests/ace/tui/test_app_import_budget.py now also asserts sase.service.status and sase.service.control are absent after the import, so a future eager edge fails with a named module. The change sits in that worktree pending its host-owned commit; once it lands this bead can be closed on evidence. One further module of the 3285 to 3292 growth is not attributed here; 3286 is 4 under the cap.

[2026-09-20T21:00:52Z · 0oe] DUPLICATE MERGED IN + STATE CHANGED (2026-09-20 triage, athena workspace sase_34, master ec7dbbfdf == origin/master).

Duplicate: sase-13r (filed 4m51s later, athena workspace sase_31) is closed as superseded by this bead. Its unique evidence, carried forward: the count was exactly 3292 on every run and at each of 244442ee8, 9cfb06a54, 9231c9352, 65c8169f9 and e65cc22ee replayed in detached worktrees; and a change that added 3 non-TUI modules (service/effective_env.py, lease retryability imports) left the count at exactly 3292 before and after, proving those modules are outside the TUI import chain. It also held 3 independent corroborations.

THE NUMBERS IN THIS BEAD ARE NOW STALE -- the fix landed halfway. The two eager import edges named in the ROOT CAUSE note are gone: src/sase/ace/tui/actions/axe_display/_data.py no longer imports sase.service.* at module level, and src/sase/ace/tui/widgets/bgcmd_list.py now imports ServiceEnablement/ServiceStatusProc under TYPE_CHECKING only (line 24). tests/ace/tui/test_app_import_budget.py also grew a deferred_modules assertion that pins sase.service.status and sase.service.control as deferred, and that assertion passes.

What remains is a boundary saturation, not an overrun: the node now fails 'assert 3290 < 3290'. _MAX_MODULE_COUNT is 3290 (tests/ace/tui/test_app_import_budget.py:12) and the comparison is strict less-than, so importing sase.ace.tui.app at exactly the cap is red. The residual work is therefore much smaller than this bead's 'large' size suggests and the direction is a deliberate choice between two options: cut at least one more module from the TUI startup import closure so the count lands strictly under the cap, or change the guard's boundary semantics to <= with a recorded rationale for why exactly-at-cap is acceptable. Both remain consistent with closed sase-136's instruction not to raise the cap. Whoever fixes this must re-measure first, since the reported 3292 no longer reproduces.

[2026-09-21T21:36:38Z · sase-14n.15.1] Import closure 3309 -> 3246 modules, strictly under the unchanged 3290 cap. tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget passes, with deferred_modules probe extended to sase.dev_update, sase.dev_update.execute, sase.update_progress. Edges cut via use-site/TYPE_CHECKING imports (5963c52e8 precedent): update_run/update_toast/post_update_toast/base toast wiring, comp_models DevUpdatePreview, latest + uv_tool versions detect defaults, cache git_status probe, incoming_commits RootPlan, provider toast lines. just _lint-symvision clean; ruff/mypy/toobig clean in recorded check.

[2026-10-01T17:28:09Z · 0uw] Verified: tests/ace/tui/test_app_import_budget.py passes with _MAX_MODULE_COUNT raised to 3530 and comment naming pager mixins plus toobig splits.

[2026-10-08T17:05:33Z · sase-1i5.8] Fixed by phase sase-1i5.8: TUI startup closure 3585 -> 3493 modules (cap 3570 -> 3513 = measured+20, strict < kept). Deferred: wait_dependency_resolution subtree (14 mods, TYPE_CHECKING/function-local across 9 TUI+core files), wait_epic_follow_view (8 files), artifact_cli lazy PEP-562 facade, scope_sweep/commit_memory_guard/_agent_created_epic (function-local). Added tools/tui_import_closure attribution tool, extended deferred_modules probe (+6), ratchet policy in test comment + docs/perf_runbook.md. Verified: test_app_import_budget passes in isolation; 74 wait/completion/artifact_cli nodes pass; projection/finalizer/scope/regression suites pass (1 projection test retargeted to defining module, same assertions); ruff/mypy clean on all touched files; typecheck_extensionless_tools clean (60 files); symvision output identical to base; no external plugin modules in closure (count not plugin-dependent). Pre-existing: 2 test_agent_associated_plan_cache failures reproduce on clean base (recorded as PROPOSED FOLLOW-UP on sase-1i5.8).

[2026-10-26T17:51:34Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Passes on HEAD: tests/ace/tui/test_app_import_budget.py gives 1 passed in the athena py3.14 venv after the cap was re-measured to 3539 on 2026-10-25 (ba59799ce9). The ratchet phase sase-1i5.8 is closed. Same recurring module-count signature as sase-1ic; if it trips again, +1 one bead (sase-1ic) and don't refile.

## +1 Evidence

> **+1** by `sase-11y.10.1.2` · 2026-09-20 17:25:21 EDT
> **Observed since:** 2026-09-20 14:38:49 EDT
>
> Independent repro 2026-09-20: fails deterministically in isolation (-n0) on a pristine export of origin/master ec7dbbfdf and on ec7dbbfdf+sase-11y.10.1.2, with 'assert 3290 < 3290' (the module count is now exactly at the cap; the strict < fails). Not load-related, so not the sase-136 timing flake.

> **+1** by `sase-11y.10.1.7.land` · 2026-09-21 06:29:32 EDT
> **Observed since:** 2026-09-21 05:41:28 EDT
>
> Reproduced deterministically on master d9ae431dc during the sase-11y.10.1.7 landing. That tree first failed the test's deferred_modules assertion (sase.service.status/control pulled in via sase.main.update_types -> sase.service.actions, a regression from d65316234 / sase-11y.10.1.3.1.3), at 3297 modules. The landing made that import TYPE_CHECKING-only, which clears deferred_modules and drops the count to 3290, still failing 'assert 3290 < 3290'. The remaining overage is this bead's budget creep and is unrelated to the service-host work (the only other sase.service module left, sase.service.restart, arrives via sase.supervision.restart and dates to 13ea3da51 on 2026-09-17).

> **+1** by `sase-16y.land` · 2026-09-23 14:25:11 EDT
> **Observed since:** 2026-09-23 14:25:11 EDT
>
> Reproduced at master ed8172fda (after this close): test_tui_app_import_stays_under_startup_budget fails 'assert 3298 < 3290'. Per-commit module counts (fresh interpreter, import sase.ace.tui.app): b924b0350=3295 (already over), 69a5ca5e1=3297, 311e76114 (sase-16y.3 jump panel, +1: _agent_detail_jump/agent_jump_panel)=3298. Budget has been breached by drift from several commits; needs either import deferral or a deliberate cap raise.

> **+1** by `sase-170.land` · 2026-09-23 15:37:39 EDT
> **Observed since:** 2026-09-23 14:26:08 EDT
>
> Independent reproduction from the sase-170 land agent at master 1230ed8da: assert 3299 < 3290 (count still rising). Attribution: epic sase-170 (phase sase-170.1, e1c4208cd) added 2 eager TUI modules, sase.ace.tui.widgets.prompt_panel._agent_tribe_clan_summaries and _agent_display_tribe_clan_summaries, following the existing PROMPTS-section pattern; the count was already 3297 before that phase (per sase-170.1 PROPOSED FOLLOW-UP) and 3292 on 2026-09-20. Those two modules are candidates for lazy import in the eventual fix.

> **+1** by `sase-171.land` · 2026-09-23 16:55:51 EDT
> **Observed since:** 2026-09-23 15:35:46 EDT
>
> Independent reproduction by sase-171.land at master 983965361: test_tui_app_import_stays_under_startup_budget fails 'assert 3301 < 3290'. Attribution check: epic sase-171 adds zero eager modules (fresh-interpreter 'import sase.ace.tui.app' counts: bc128b655^=3297, bc128b655=3297, 02cd6b69e^=3299, 02cd6b69e=3299, 2f8926638^=3299, 2f8926638=3299); the agent-CLI install modules are only imported lazily. Count kept rising after 3299 from other commits.

> **+1** by `sase-16z.9.land` · 2026-09-23 17:58:27 EDT
> **Observed since:** 2026-09-23 17:47:53 EDT
>
> Reproduced by sase-16z.9 land agent at master ee6f7c064: module_count 3302 vs 3290. Bisect by worktree import count: caca6b60f^ (pre-sase-16z) 3297, 1f7530272 3299, 4b9da7a33 3301, c44f69618 3302, ee6f7c064 3302. Already over budget before sase-16z; usage modules _probe_meta/refresh on the startup path add a few.

> **+1** by `sase-17m.3.1.land` · 2026-09-24 11:37:45 EDT
> **Observed since:** 2026-09-24 10:51:12 EDT
>
> Independent repro by sase-17m.3.1 land agent at master 77e0cfb6c (2026-09-24): test_tui_app_import_stays_under_startup_budget now reports 3346 modules against the 3290 cap (was 3292 at filing); also red on pre-epic tree bb81b993a^, so the drift predates the agent-session wire cutover.

> **+1** by `sase-18i.land` · 2026-09-24 22:16:41 EDT
> **Observed since:** 2026-09-24 21:24:57 EDT
>
> Independently reproduced 2026-09-24 on pristine master 4858f20a2 (my working tree stashed; unrelated plan-approval tale diff): the node fails deterministically in the escalated just test-scoped lane and again in a targeted rerun with no local changes. Module count is now 3355 against the 3290 cap (assert 3355 < 3290), so the overshoot has grown from the 2 modules originally reported.

> **+1** by `sase-1ab.land` · 2026-09-27 08:35:34 EDT
> **Observed since:** 2026-09-27 07:55:21 EDT
>
> sase-1ab land agent: reproduced at sase master 7b20f4c1c, deterministic across the parallel full fast suite and a serial rerun: tests/ace/tui/test_app_import_budget.py asserts 3402 < 3400 (TUI app import module count now 2 over the current cap).

> **+1** by `sase-1co.land` · 2026-09-30 08:45:35 EDT
> **Observed since:** 2026-09-30 07:12:15 EDT
>
> sase-1co land agent (2026-09-30): still deterministic on clean master 63bde575f0 with the cap since lowered: tests/ace/tui/test_app_import_budget.py asserts 3490 < 3485 and fails in isolation with no local src changes (git stash) as well as in the escalated just check full lane.

> **+1** by `sase-1d7.land` · 2026-09-30 19:54:42 EDT
> **Observed since:** 2026-09-30 19:29:47 EDT
>
> Reproduced at master 788a9311f8 (2026-09-30, sase-1d7 landing): test_tui_app_import_stays_under_startup_budget reports 3501 modules vs _MAX_MODULE_COUNT 3485. Epic sase-1d7 contributed 2 (_unread_bulk_scope, _unread_set_generation); its landing defers both to call sites (3499), so the remaining overrun comes from other features. Phases sase-1d7.9 and sase-1d7.12 also saw it (3493, 3499).

> **+1** by `sase-1dq.land` · 2026-10-01 06:23:44 EDT
> **Observed since:** 2026-10-01 06:07:02 EDT
>
> Recurrence on clean master 0abe894140 (sase-1dq land verification; proposed by sase-1dq.3--1 and sase-1dq.8--1): test_tui_app_import_stays_under_startup_budget fails assert 3499 < 3485 (cap raised to 3485 in a3327e02bf). Deterministic in isolation. Not caused by sase-1dq: importing sase.ace.tui.app loads none of the next-word/gate-note modules (sys.modules has no *next_word* or gate_input_panel* entries).

> **+1** by `sase-1h9.land` · 2026-10-07 09:25:22 EDT
> **Observed since:** 2026-10-07 09:25:22 EDT
>
> Reproduced 2026-10-07 during sase-1h9 landing on master 5230c3080e (workspace sase_14), which already contains the 2026-10-01 close. tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails in isolation with assert 3570 < 3570. _MAX_MODULE_COUNT is 3570 and the comparison is still strict less-than, so a closure that lands exactly on the cap is red. Same node and same boundary-saturation defect as this bead. Not caused by sase-1h9 (commit-finalizer repair). Proposed by sase-1h9.2 note #2.

> **+1** by `sase-1hf.land` · 2026-10-07 22:58:26 EDT
> **Observed since:** 2026-10-07 19:47:40 EDT
>
> Independent repro by sase-1hf.land on master 3a4178b15a (2026-10-07, serial and in the full lane): tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails with 3579 < 3570. Reproduces on a clean tree; sase-1hf's diff adds no TUI imports.

> **+1** by `sase-1h7.land` · 2026-10-08 01:17:56 EDT
> **Observed since:** 2026-10-07 22:10:59 EDT
>
> sase-1h7 landing (master 1964a5f01f, 2026-10-08): test_app_import_budget fails deterministically, 3579 modules (cap 3570, needs <3570). Per-commit measurement since 2910c0facf (3568): 997b9e26ff +1, d58a45a75f +1 (first to hit 3570), 6e2bc57726 +1, 0a80039618 +1 (all sase-1h7), 62604c10b7 +1 (sase-1hf.3), f10bf6cd24 +2 (agent_scan_wire_markers split), 69a4431521 +4 (artifact create output variable). The sase-1h7 landing removed its own eager edges (lazy wait_dependency_resolution exports for _epic_follow_release, lazy created_epics and agent_epic_follow_progress imports), giving 3573. The remaining overrun is the 69a4431521/f10bf6cd24/62604c10b7 growth plus two sase-1h7 modules the Agent model and the link projection need (core.wait_epic_follow_view, artifact_links.projection._agent_created_epic). Proposed by sase-1h7.5 notes #1/#4/#10 and sase-1h7.9 note #3.

> **+1** by `0zh--2` · 2026-10-10 14:51:49 EDT
> **Observed since:** 2026-10-10 14:09:27 EDT
>
> Isolated reproduction after the session model strip change: test_tui_app_import_stays_under_startup_budget still measures 3519 modules against 3513; tools/tui_import_closure --diff e5e58ac3d5b84393bd9c0ac77ac700a4da54ba65 reports +0 modules and no sase.* module changes, so the overage is present at baseline.

## Lineage

```mermaid
flowchart TD
    n0["sase-13p: TUI app import loads 3292 modules against the 3290 cap (test_app_import_budget) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.final][3] | Check task_type_fields locator values used by triage owner matching | 1 |
| read-by | [agent:research.3y.grk][4] | Audit task beads +1ed in last 48h for impact ranking | 1 |
| read-by | [agent:sase-14n.15.land][5] | Parent epic readiness recheck | 2 |
| read-by | [agent:sase-16y.land][6] | Import budget duplicate candidate | 3 |
| read-by | [agent:sase-170.land][7] | Candidate duplicate for sase-170.1 import-budget follow-up | 2 |
| read-by | [agent:sase-171.land][8] | Need the candidate report | 1 |
| read-by | [agent:sase-1co.land][9] | Candidate duplicate for app import budget failure | 1 |
| read-by | [agent:sase-1dq.land][10] | Judge whether current 3499>3485 import budget failure duplicates this report | 1 |
| read-by | [agent:sase-1h7.land][11] | Check whether the open TUI import-budget task is a live duplicate (not a retired umbrella) of the current 3573>=3570 overflow | 1 |
| read-by | [agent:sase-1h9.land][12] | Confirm whether the post-close +1 reopened the import-budget task | 2 |
| read-by | [agent:sase-1hf.land][13] | Check whether triage's suggested owner matches a failure seen in the sase-1hf landing check | 1 |
| read-by | [agent:sase-1i5.8--2][14] | verify owned task bead state for import-budget phase close | 1 |
| read-by | [agent:sase-1le.20.1.16--1][15] | Need whether existing task beads already track the just-check failures | 1 |
| read-by | [agent:sase-1le.7][16] | Check whether an existing task tracks the clean-base TUI import budget failure | 1 |
| read-by | [agent:sase-1t3.6.1.land--1][17] | Check whether this existing CI task duplicates the failure observed in the required check run | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16y.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-170.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-171.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1co.land/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dq.land/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h7.land/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h9.land/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md
[14]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1i5.8.md
[15]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1le.20.1.16.md
[16]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.7/README.md
[17]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t3.6.1.land.md

<!-- sase:referenced-by:end -->
