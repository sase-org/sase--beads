# Bead: sase-10h — Gate approval never blocks on weighted capacity

[Bead Pages](../README.md) / sase-10h

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.fa](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.fa.md) · **Assignee:** `sase-10h.land`
**Created:** 2026-09-13 19:13:24 EDT
**Plan:** [202609/gate\_admission\_never\_blocks\_approval.md](https://github.com/sase-org/sase--plans/blob/main/202609/gate_admission_never_blocks_approval.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/gate_admission_never_blocks_approval.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/gate_admission_never_blocks_approval.md

<!-- sase:links:end -->

## Description

Answering a tale/epic plan gate on a machine at full weighted runner capacity completes promptly: the coder agent launches and parks as QUEUED, and the epic-launch monitor starts immediately with an explicit queue weight of 0.

## Notes

[2026-09-14T11:13:41Z · sase-10h.land] LANDING AUDIT (2026-09-14): Verified child notes, source, and history. Phase 1 is present in sase-core commit e3e926f (explicit zero record weights remain non-occupying/non-reusable; queue directives remain positive) and its focused Rust tests remain in tree. Phase 2 is present in SASE commit 78570c0611; later wait-slot split 66a46b8cc3 and durable gate-decision work c8152f4978 preserve the one-shot non-parking callback and gate answer coverage. Phase 3 was incorrectly closed: no sase-10h.3 commit exists, and the current StartMonitorRequest/start_epic_launch_monitor/create_monitor_member path still only inherits the planner weight. Later monitor/test refactors c12285ffd4, 8894213c95, and fc9a8317c5 define the current integration points. Prepared and validated a medium tale containing only the missing phase-3 implementation and drift integration. PROPOSED FOLLOW-UP outcomes from sase-10h.1: declined all three as resolved by later core commits. cargo fmt --all -- --check now passes (d0ec62c later touched retention.rs); a86cd9e raised provider-priority LOCK_TIMEOUT from 250ms to 1s and the reported concurrency test passed within cargo test --workspace; a86cd9e/d0ec62c rewrote the fleet test setup and the formerly deterministic gateway test passed focused and in the full workspace suite. Full cargo test --workspace passed, including 2697 sase_core tests and 164 sase_gateway tests. No task bead was warranted.

[2026-09-14T12:21:14Z · sase-z4.6.5.4.6.land] DISCOVERED ISSUE (sase-z4.6.5.4.6 land agent, 2026-09-14; not caused by that epic): at master 8bd8fb891d, two tests that commit added fail deterministically, locally and in Master Gate run 34840740636. (1) tests/ace/tui/test_fleet_agents_projection.py::test_project_fleet_agents_carries_remote_explicit_zero_queue_weight raises IndexError at line 193 because projection.fleet_rows is empty, so the remote explicit-zero row is dropped before projection. (2) tests/fakey/test_monitor_capacity_e2e.py::test_epic_launch_shaped_zero_weight_monitor_frees_full_capacity_for_its_workers: the epic-phase-worker fails with RunnerSlotAdmissionError 'live snapshot is invalid', meaning the explicit weight-0 monitor claim makes the capacity snapshot fail closed. Local environment: sase-core-rs 0.34.26 wheel, sase-core-revision a86cd9e9. Likely the installed/pinned binding does not carry sase-core e3e926f explicit-zero record support (it is not published or pinned), or the Python admission records still reject weight 0. Both reproduce serially without xdist. The other sase-z4.6.5.4.6 lifecycle tests in the same file still pass. No task bead was created; routed here as the causal active epic.

[2026-09-26T18:32:33Z · sase-19x.land] DISCOVERED ISSUE: Proposed by sase-19x.5 note #4 during an unrelated full-suite check: tests/fakey/test_gate_capacity_custom_e2e.py::test_detached_gate_route_reacquires_runner_slot_capacity_through_the_real_cli failed once under loaded parallel execution and passed focused on the unchanged tree. This tests this active epic's gate capacity/admission path. Fail rate unknown beyond one fail/one focused pass; check test isolation and timing in landing verification.

[2026-10-24T19:47:45Z · sase-1nn.8.4.land--5] DISCOVERED ISSUE (release gate recheck, 2026-10-24): master commit c594443dc78c5acde55e25f25c73e573647e5560 adds the zero-weight monitor start weight option. Exact-head Master Gate 40124909544 at this SHA fails tests/completion/test_kind_coverage.py::test_every_value_slot_is_kinded_choiced_or_hinted because monitor/start:weight has no completion kind, choice, or hint, and fails tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift plus test_current_structural_view_matches_checked_in_snapshot because the checked-in completion spec is stale. This is in the zero-weight monitor start surface and remains unresolved.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-10h.1](sase-10h.1.md) | Allow explicit zero-weight capacity records in the Rust core | ✓ closed | medium | 2026-09-13 | 1 | 1 |
| [sase-10h.2](sase-10h.2.md) | Make gate-shell execution admission non-blocking | ✓ closed | medium | 2026-09-13 | 1 | 1 |
| [sase-10h.3](sase-10h.3.md) | Epic-launch monitor carries explicit weight 0 and full-capacity acceptance | ✓ closed | medium | 2026-09-13 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-10h: Gate approval never blocks on weighted capacity [in_progress]"]
    n1["sase-10h.1: Allow explicit zero-weight capacity records in the Rust core [closed]"]
    n2["sase-10h.2: Make gate-shell execution admission non-blocking [closed]"]
    n3["sase-10h.3: Epic-launch monitor carries explicit weight 0 and full-capacity acceptance [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-10h.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-10h.1/README.md) | [sase-10h.1](sase-10h.1.md) | 1 |
| [bbugyi200.athena.sase-10h.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-10h.2/README.md) | [sase-10h.2](sase-10h.2.md) | 1 |
| [bbugyi200.athena.sase-10h.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-10h.3.md) | [sase-10h.3](sase-10h.3.md) | 0 |
| [bbugyi200.athena.sase-10h.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-10h.land.md) | [sase-10h](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e3e926f`](https://github.com/sase-org/sase-core/commit/e3e926f7f544aa6698f4493ded815d4a3c3c3ff2) | feat(runner\_capacity): accept explicit zero-weight capacity records | [sase-10h.1](sase-10h.1.md) | 2026-09-13 19:49:26 EDT |
| sase | [`78570c0`](https://github.com/sase-org/sase/commit/78570c06110f05075acf44ac3d1cc847ee0caa1d) | fix(gate-shell): do not block gate execution on runner capacity | [sase-10h.2](sase-10h.2.md) | 2026-09-13 20:00:35 EDT |
| sase | [`8bd8fb8`](https://github.com/sase-org/sase/commit/8bd8fb891dd95d776dd06a712864de23d48d4c34) | fix(monitor): preserve explicit zero queue weight through capacity and fleet projections | [sase-10h](README.md) | 2026-09-14 07:56:24 EDT |
| sase-core | [`sase-core@3f1ca28`](https://github.com/sase-org/sase-core/commit/3f1ca286e53b7e702c92f8a9662dcd77c3777e9d) | fix(fleet\_contract): accept explicit zero queue weight in scan and validation | [sase-10h](README.md) | 2026-09-14 07:59:30 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.q.cdx][1] | Check whether the prerequisite capacity, fleet, service, and refresh contracts for roadmap E7-E8 have settled | 1 |
| read-by | [agent:research.q.cld][2] | Check prerequisite/status for E6-E8 re-evaluation | 1 |
| read-by | [agent:research.q.grk][3] | Confirm whether all-phases-closed capacity epics are still open like E4 | 3 |
| read-by | [agent:research.q.mus][4] | E6-E8 admission substrate status | 1 |
| read-by | [agent:sase-1nn.8.4.3.2][5] | Need routing from the c594443dc7 Master Gate completion failure | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.mus/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nn.8.4.3.2/README.md

<!-- sase:referenced-by:end -->
