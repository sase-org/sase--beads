# Bead: sase-20w.3 — Keep startup queued and reconcile stale Bob notes

[Bead Pages](../README.md) / [sase-20w](README.md) / sase-20w.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ok](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ok.md) · **Assignee:** `sase-20w.3` · **Size:** medium
**Created:** 2026-12-19 08:42:25 EST
**Plan:** [202612/bob\_launch\_status.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_launch_status.md)

## Description

bridge: use the host facts in sase-bob, preserve real uncertainty alerts, and replay the incident through harvest and the host APIs.

## Notes

[2026-12-19T16:28:52Z · sase-20w.3] PROPOSED FOLLOW-UP: test_core_evaluator_holds_a_blocked_waiting_grant fails identically on clean sase-bob base (CLAIMED not HELD with real SaseAdmission.evaluate); needs host-journal/core-revision triage

[2026-12-19T16:29:01Z · sase-20w.3] PROPOSED FOLLOW-UP: test_research_harvest_grant_proof_and_declined_via_tick fails identically on clean sase-bob base (IndexError, no CLAIMED row); needs harvest research-grant triage

[2026-12-19T16:36:36Z · sase-20w.3] HANDOFF TO LAND: bridge work complete and verified (see close-note draft in turn transcript); sase bead close refused solely by origin/master Justfile row --epic-symbol sase-20w.3(launch_proc_status), which only landing can clear. Working tree re-keys that row to still-open parent sase-20w and adds the launch_proc_status URI pragma in src/sase/bead/approved_launch.py. At landing, drop the re-keyed row (pragma stands alone) and close sase-20w.3. sase-bob consumer (SaseAdmission/FakeAdmission launch_proc_status + harvest Queued/repair logic, docs, 8 new tests) is in the linked sase-bob checkout for its own commit.

## Dependencies

- **Depends on:** [sase-20w.2](sase-20w.2.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20w.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.3/README.md) | [sase-20w.3](sase-20w.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ea0dfb1`](https://github.com/sase-org/sase/commit/ea0dfb157f0c683f13da0273efc7f53ac60ef0d2) | feat(bob-launch): keep startup Queued via host proc status and repair stale notes | [sase-20w.3](sase-20w.3.md) | 2026-12-19 11:38:54 EST |
| sase-bob | [`sase-bob@81d382c`](https://github.com/bobs-org/sase-bob/commit/81d382c4fb210fb81bea5c696c1810b61aba9ed6) | feat(bob-launch): keep startup Queued via host proc status and repair stale notes | [sase-20w.3](sase-20w.3.md) | 2026-12-19 11:42:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20w.2][1] | Check dependency status and notes on phase bridge | 1 |
| read-by | [agent:sase-20w.3][2] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20w.3/README.md

<!-- sase:referenced-by:end -->
