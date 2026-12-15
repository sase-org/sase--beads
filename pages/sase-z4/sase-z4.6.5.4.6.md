# Bead: sase-z4.6.5.4.6 — Finish weighted-capacity lifecycle and published-package proof

[Bead Pages](../README.md) / [sase-z4.6.5.4](sase-z4.6.5.4.md) / sase-z4.6.5.4.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-z4.6.5.4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-z4.6.5.4.land.md) · **Assignee:** `sase-z4.6.5.4.6.land`
**Created:** 2026-09-12 06:29:14 EDT · **Closed:** 2026-09-14 08:22:36 EDT
**Plan:** [202609/weighted\_capacity\_lifecycle\_and\_release.md](https://github.com/sase-org/sase--plans/blob/main/202609/weighted_capacity_lifecycle_and_release.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/weighted_capacity_lifecycle_and_release.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/weighted_capacity_lifecycle_and_release.md

<!-- sase:links:end -->

## Description

Prove real weighted monitor and gate handoffs on the integrated tree and deliver a compatible published SASE, core, and research-plugin cohort.

## Notes

[2026-09-14T01:59:47Z · sase-zt.6.5.land] DISCOVERED ISSUE: PROPOSED BY sase-zt.6.5.3 note #6. Current selection-health reports tests/research/test_swarm_capacity_weights.py::test_installed_research_swarm_quarter_weights_fill_one_fakey_capacity_unit, including one clean-tree record, while the node passed the phase final full test-cost run. No exact task matched. Routed here because this active epic owns weighted-capacity lifecycle and published research-package acceptance; preserve it as filed flake debt without weakening the capacity assertion.

[2026-09-14T02:05:51Z · sase-zt.6.5.land] NODE-ID UPDATE for the sase-zt.6.5.3 note #6 proposal routed here: the current collectable ID is tests/fakey/test_runner_slots_e2e.py::test_installed_research_swarm_quarter_weights_fill_one_fakey_capacity_unit.

[2026-09-14T12:19:24Z · sase-zn.9.land--2] DISCOVERED ISSUE: Commit 9dbc850062 'refactor(ops): split agent command helpers' (2026-09-14 04:14 EDT, agent toobig-5c.agent.0, trailered to this epic's now-closed phase sase-z4.6.5.4.6.3) broke three master tests by not updating static-audit fixtures for the new file layout: tests/test_agent_tribe_terminology.py::test_current_source_avoids_agent_tag_identifiers (allowlist still names agent.py while the agent_tag line moved to _agent_revert.py:91) and both nodes of tests/test_agent_artifact_dismissed_save_audit.py (_REVIEWED_DISMISSED_SAVE_CONTEXTS still keys agent.py:_apply_cleanup_payload, now in _agent_cleanup.py). All three fail deterministically in isolation at master HEAD; independently reproduced during the sase-zn.9 landing's just check-full on 2026-09-14 (monitor hx7zy0pk3ve8), whose diff never touches src/sase/ops/**. Duplicate branch also applies: corroborated ready CI task sase-10s (+1 with the two dismissed-save-audit nodes added as same-commit scope); no new task created. This epic's land agent should confirm sase-10s's fix landed (or fold it in) before closing.

[2026-09-14T12:22:36Z · sase-z4.6.5.4.6.land] LANDED 2026-09-14 at SASE master 8bd8fb891d (rebased), research master 9b36ea8. VERIFIED: read the epic's 2 notes, all 3 phases and their 4 notes, the plan, the parent audit file:explicit:d4190118a754296843815658, and the commits de85730bf6, 1690400b2f and research 1a7643f/9b36ea8. lifecycle-proof (.1, de85730bf6): the weight-2 monitor --next test now authors next_action at creation and dispatches through real settle_proc_shell -> launch_followup_agent -> continuation reservation/adoption, parsing successor weight from the real %queue directive. Weight-2 monitor timeout and crash reclaim leave an unrelated owner intact. notification_gates.service._resolve_auto_gate now binds gate-shell callbacks, reuses the creator's claim and settles the shell (covered by test_creation_time_auto_resolved_shell_gate_reuses_creators_claim_without_double_charge). queue_launch_prefix uses _first_present and resolve_authored_queue_capacity, so explicit zero priority/capacity survives. package-contract (.2): the research core window is >=0.34.23,<0.35.0 with canonical capacity= expansion, and runners=0 is rejected. published-proof (.3): the user closed it because releases are blocked pending test-suite repair and directed another verification route, so published-wheel proof is NOT claimed (PyPI still serves sase 0.17.1 and research 0.2.0). Substitute source-integration proof: current SASE tree + published sase-core-rs 0.34.26 wheel + editable linked research checkout 9b36ea8. 60 focused monitor/gate/runner-slot/gate-to-admission tests passed. The four-quarter-weight research test executed (no stale-plugin skip) and passed 5 of 5. After rebase, 265 tests across capacity, lineage, snapshot parity, fleet, sdd_store, completion snapshot and marker audit ran: 263 passed, 2 failed, both from sase-10h (below). Research master CI 34838947926 and release PR #2 CI 34838986742 (3.12 and 3.13) are green, which resolves .3 PROPOSED FOLLOW-UP #1 (research smokes now use plan_typed_launch_units), so no new task was filed. sase-z5 re-verified: registry and Off branch still absent; acceptance evidence appended there; runner-slots troubleshooting doc still covers restarting and draining old schedulers. FLAKE DEBT (epic notes #1/#2): all 59 selection-health records come from full runs 2026-09-10..2026-09-13T14:00Z, before fix 1690400b2f. They were deterministic plugin-dependent failures, not flakes, so the raw baseline node was replaced with fixed-at 2026-09-14T01:41:24Z without weakening the assertion; selection_health --fail-on-new-flake exits 0. INTEGRATION: reviewed the 124 commits after 2026-09-12 06:29. 78570c0611 (non-blocking gate claim), c8152f4978 (durable decision acceptance), 93f3d58911 (indexed gate-shell lookup) and 74d532a22d (core floor 0.34.26) are compatible, with passing coverage. Toobig split 9dbc850062, which carries this epic's .3 bead key, broke the dismissed-save and tribe-terminology audits; repaired their paths to _agent_cleanup.py and _agent_revert.py (4 passed). 8bd8fb891d's two new zero-weight tests fail locally and in Master Gate 34840740636; that is sase-10h's work, recorded as DISCOVERED ISSUE on sase-10h, no task. Other red Master Gate nodes not caused by this epic: shells_substrate (from c12285ffd4, existing task sase-10p), bead work capacity/preflight since 93f3d58911, and the core-binding scan (6a60ee5fb7), justfile lint and proc observer nodes; left to the user's ongoing test-suite repair. CHECKS: just check lint gates all pass. Its scoped lane got 674 passed / 4 failed, all pre-existing master failures (core-binding scan x3, justfile lint). just check-full was not run because master is red for unrelated reasons and releases are blocked on that repair. sase bead epic-symbols: none.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-z4.6.5.4.6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-z4.6.5.4.6.land/README.md) | [sase-z4.6.5.4.6](sase-z4.6.5.4.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d2687b6`](https://github.com/sase-org/sase/commit/d2687b6799fbb9abce31e49c40ab3c43a616219f) | test(capacity): retire quarter-weight research flake evidence and repair split audit paths | [sase-z4.6.5.4.6](sase-z4.6.5.4.6.md) | 2026-09-14 08:28:53 EDT |
| sase--plans | [`sase--plans@1d80322`](https://github.com/sase-org/sase--plans/commit/1d80322d4df6eda72d441222a811a3173b8ff038) | docs(plans): mark weighted capacity lifecycle and release plan done | [sase-z4.6.5.4.6](sase-z4.6.5.4.6.md) | 2026-09-14 08:31:39 EDT |
