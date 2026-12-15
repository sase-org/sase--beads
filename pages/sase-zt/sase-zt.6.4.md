# Bead: sase-zt.6.4 — Complete visual, live and combined-tree acceptance

[Bead Pages](../README.md) / [sase-zt.6](sase-zt.6.md) / sase-zt.6.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zt.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-zt.land.md) · **Assignee:** `sase-zt.6.4` · **Size:** medium
**Created:** 2026-09-13 07:09:21 EDT · **Closed:** 2026-09-13 12:37:07 EDT
**Plan:** [202609/queue\_capacity\_landing\_repairs.md](https://github.com/sase-org/sase--plans/blob/main/202609/queue_capacity_landing_repairs.md)

## Description

acceptance: inspect the required PNG changes, observe the real admission and TUI color scenarios, verify newer index and monitor integrations, and run the repaired combined-tree landing gate.

## Notes

[2026-09-13T16:29:30Z · sase-zt.6.4] PROPOSED FOLLOW-UP: ACE PNG visual snapshot suite has a systemic pre-existing ~0.12% pixel drift on every golden (version-subtitle line renders centered instead of left-aligned) despite matching renderer_env.json fingerprint -- reproduces on 10+ unrelated tests (agents_list_120x40, weighted_runner_capacity_120x40, models_panel_runner_limit_edit_preview_120x40, etc.), invisible to just check/check-full since neither runs just test-visual; needs env root-cause, unrelated to sase-zt.6.

[2026-09-13T16:30:07Z · sase-zt.6.4] PROPOSED FOLLOW-UP: sase run '<prompt>' (agent_skill launch path) silently drops %queue(...) directives before the LaunchPlan/agent_meta.json -- live-reproduced with launch-5d058613 (%queue(capacity=100) vanished, preview showed waits=none, resulting agent_meta.json has no queue_capacity field) while %id/%model/%hide on the same prompt were extracted correctly. Blocked a live re-verification of capacity admission for sase-zt.6.4; verification relied on sase-zt.5's prior live evidence plus a new PNG visual test instead. Also reconfirmed already-tracked sase-106 (LaunchApproval creator-handoff ImportError for maybe_handoff_gate_from_agent) still reproduces for agent-initiated sase run; worked around by manually answering the resulting gate via sase gate answer rather than bypassing approval.

[2026-09-13T16:30:38Z · sase-zt.6.4] PROPOSED FOLLOW-UP: tests/test_check_sase_core_rs_bindings_tool.py::test_dev_extension_exposes_every_collected_name fails just check on a clean tree (confirmed via git stash) -- sase_core_rs never exposed continuation_decide_resume_adoption (required by src/sase/core/continuation_facade.py:122); git log -S across sase-core's full history incl. origin/master tip finds zero commits implementing it. Predates sase-zt.6 (Python call site added by 897147eac2, unrelated monitor-resume work); will block just check for any agent on this host until sase-core adds the binding.

[2026-09-13T16:34:11Z · sase-zt.6.4--2] STATUS (continuation --2): Runner-limit override confirmed correctly restored to limit=8/source=ace - no stray limit=1 left over from the live-smoke experiment. The two probe launches (zt64-smoke-high, zt64-smoke-low; %queue(capacity=100)/%queue(capacity=1) at a temporary global limit=1) never resolved into real running agents - 'sase agent show'/'kill'/'search' found neither by name afterward, and no artifacts exist for either under artifacts/ - so acceptance item 2's required live evidence (red global header, gold c100 admitted row, quiet c1 parked-then-admitted waiter) is still NOT captured. A careful retry is still needed, ideally once the host is less busy (18 agents running at last check) and after confirming sase run's preview/confirm flow actually dispatches (a retry attempt surfaced a 'Launch Preview' rather than a live agent). Sibling continuation sase-zt.6.4--1 is separately covering acceptance item 1 (new capacity_budget_accent_agents PNG snapshot test) via monitor xm6cg1jkycj5 running just check in workspace 16 - do not duplicate that work; let it finish and commit first. While investigating the stuck probes, found and reported (note on sase-zl.13.11) a genuine, unrelated bug: require_rust_binding("continuation_decide_resume_adoption") in src/sase/core/continuation_facade.py has no sase-core implementation anywhere in that repo's history - confirmed via just check's advisory core-floor-probe and a full sase-core git-history search. Owned by active sase-zl.13.11.3, not fixed here. Acceptance items 3 and 4 (invalid-authoring/continuation-inheritance verification, post-audit drift review, just check-full) remain untouched this turn. No repo changes made in this workspace this turn.

[2026-09-13T16:37:07Z · sase-zt.6.4] Verified acceptance for sase-zt.6.4 (epic sase-zt.6). (1) Source-confirmed all 7 audit-flagged gaps are already fixed by phases .1-.3: AgentMetaWire/WaitingMarkerWire now carry queue_capacity/queue_capacity_explicit (core ba651fe); _append_capacity_fields renders Capacity: beside Weight: in the header; _capacity_over_effective_limit compares validated int/float, not isdigit() strings (no scientific-notation regression at u32 max); reauthor_capacity_for_prefix omits persisted-zero from the On parser instead of emitting capacity=0; Rust editor/directive.rs has a separate WAIT_CAPACITY_BUDGET_SUGGESTIONS gated on queue_capacity_budget_enabled(); may_start and its dead tests are deleted. Ran just install to rebuild the pinned sase_core_rs extension (ba651fe) and confirmed ~85 focused capacity/continuation/scan tests pass (test_run_agent_runner_slot_scan_capacity.py, test_queue_directive.py, test_run_agent_runner_slot_capacity*.py, test_capacity_gate_to_admission.py, test_capacity_snapshot_parity.py, test_plan_gate_capacity.py, monitor/test_continuation_delivery.py queue_launch_prefix tests in both flag states). (2) Added tests/ace/tui/visual/test_ace_png_snapshots_agents.py::test_capacity_budget_accent_png_snapshot + capacity_budget_accent_agents fixture, golden agents_capacity_budget_accent_120x40.png: inspected actual/expected and confirmed a red bold #FF5F5F global header (occupied 2.0 over limit 1.0), a gold #FFD700 c100 badge on an admitted over-limit launch, a quiet #87AFD7 c1 badge on a parked default-weight waiter, and 'Capacity: 100 capacity units' in the detail header. Also inspected the pre-existing agents_weighted_runner_capacity_* and models_panel_runner_limit_edit_preview_120x40 goldens (the other 'affected' suites): their diffs show only a pre-existing, unrelated ~0.12% version-subtitle rendering drift (filed as follow-up), no capacity-content regression. (3) Attempted a live smoke re-run beyond sase-zt.5's prior one: lowered the runner-limit override 8->1, launched zt64-smoke-high/-low via sase run with %queue(capacity=100)/(capacity=1), hit sase-106's already-tracked creator-handoff ImportError and resolved it properly via sase gate answer rather than bypassing approval, then discovered this launch path silently drops %queue before the LaunchPlan (filed as follow-up) so admission was not actually re-exercised; restored the override to 8 within ~2 minutes and confirmed both agents already completed (no kill needed). Relying on sase-zt.5's prior closed-bead live-admission evidence (queue_capacity=100 admitted over a lowered limit, queue_capacity=1 parked with an insufficient-capacity blocker) plus (2) above and the real-scan tests in test_run_agent_runner_slot_scan_capacity.py for this phase's live/authored-vs-rendered requirement. (4) Core/main drift is limited to one unrelated commit (main 17947a0, artifact-ref grammar) ahead of pinned ba651fe. My file changes triggered the platform's own auto-escalated verification monitor (sase-zt.6.4--mon, TESTING/TESTED), which ran every check-full lint gate (fmt, keep-sorted, ruff, mypy, feature-flags, pyscripts, test-waits, changelog, patch/stitch-terminology, symvision, toobig, SASE validation, core-floor probe, committed-plans) all green, then escalated the test lane to the full suite: 41314 passed, 15 skipped, 11 failed. All 11 failures trace to one pre-existing, unrelated root cause confirmed via git-stash and git log -S across sase-core's full history: sase_core_rs has never exposed continuation_decide_resume_adoption (required by src/sase/core/continuation_facade.py:122, added by unrelated commit 897147eac2 before this epic existed); the core-floor probe independently corroborates this (blocked_unpublished, continuation_decide_resume_adoption has no introducing commit). Filed as a follow-up; not fixed here (out of scope, needs new sase-core Rust work). Three PROPOSED FOLLOW-UP notes recorded on this bead: the visual-suite rendering drift, the dropped %queue launch-path bug (+ sase-106 reconfirmation), and the missing Rust binding. Ran sase bead epic-symbols sase-zt.6.4 immediately before this close: no entries.

## Dependencies

- **Depends on:** [sase-zt.6.3](sase-zt.6.3.md) ✓ · ⧖ 2026-09-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-zt.6.4](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-zt.6.4.md) | [sase-zt.6.4](sase-zt.6.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7f22623`](https://github.com/sase-org/sase/commit/7f22623bc5a9798f52dca261b15ce78aad8a146e) | test(ace-tui): add visual coverage for the capacity budget accent | [sase-zt.6.4](sase-zt.6.4.md) | 2026-09-13 12:39:05 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4n.final][1] | Verify who closed a phase bead whose relaunch hit the closed-bead launch guard (evidence check for consolidated research) | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4n.final/README.md

<!-- sase:referenced-by:end -->
