# Bead: sase-1yx.6.1.1 — sase-core + sase · refuse blocked task beads on every launch surface

[Bead Pages](../README.md) / [sase-1yx.6.1](sase-1yx.6.1.md) / sase-1yx.6.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.md) · **Assignee:** `sase-1yx.6.1.1` · **Size:** medium
**Created:** 2026-12-16 10:48:45 EST · **Closed:** 2026-12-16 13:21:35 EST
**Plan:** [202612/bob\_loop\_epic3\_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic3_enforcement.md)

## Description

launch-blockers: expose the core active-blocker computation through sase_core_rs and refuse a task bead with an open dependency in sase bead work, the launch submitter, the TUI and TaskTriage, with one teaching message.

## Notes

[2026-12-16T18:21:19Z · sase-1yx.6.1.1] PROPOSED FOLLOW-UP: sase tool run check 52d597df8fbc589d948b4b31bf54a5f8 failed two NEW scoped tests already tracked as flakes — sase-uz (test_chops_run_concurrently 2.2s vs <1.8s under load1 40-90) and sase-1rv (pane_grid test_outputs_stay_valid Hypothesis too_slow, 8 inputs/1.03s, seed 172379121289643545730805961104296508858). Lint/docs/symvision green; 66668 passed. +1 recorded on both. Close this phase anyway per check-failure-on-clean-base rule.

[2026-12-16T18:21:35Z · sase-1yx.6.1.1] Verified: sase-core active_blocker_ids_for_store + PyO3 bead_active_blocker_ids (open/closed/missing targets; missing stays satisfied); private _task_launch_blockers/_task_launch_blocked_message teaching sase bead dep rm; refuse on bead work (exit 2, including dry-run), submit_task_launch_task (TaskLaunchBlocked before proc), TaskTriage Launch + flag keep/remove (GateError task_launch_blocked), TUI session worker row message; gateable_beads skips blocked READY non-flag tasks and tick leaves pending TaskTriage gates; unblocked and missing-target paths still launch. Docs on bead-work and bead-triage. sase-core check green (aeada50bbc574c5e9f06084267ba6a7d). sase check 52d597df8fbc589d948b4b31bf54a5f8 lint/docs/symvision green, 66668 passed; two NEW scoped flakes already tracked as sase-uz and sase-1rv (PROPOSED FOLLOW-UP). epic-symbols clean.

## Dependencies

- **Blocks:** [sase-1yx.6.1.6](sase-1yx.6.1.6.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.1/README.md) | [sase-1yx.6.1.1](sase-1yx.6.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@3fb4d4f`](https://github.com/sase-org/sase-core/commit/3fb4d4f70585db4e48c58cd3379982e5261e9ffd) | feat(bead): expose active\_blocker\_ids through PyO3 | [sase-1yx.6.1.1](sase-1yx.6.1.1.md) | 2026-12-16 13:41:52 EST |
| sase | [`36b700c`](https://github.com/sase-org/sase/commit/36b700c4bb5febee8ef841c81af951ed0cc26687) | feat(bead): refuse task launch when a bead has active blockers | [sase-1yx.6.1.1](sase-1yx.6.1.1.md) | 2026-12-16 13:47:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.1][1] | Need the phase scope and design file | 3 |
| read-by | [agent:sase-1yx.6.1.land][2] | Confirm exact forwarded proposals, planning-only notes and phase statuses before proposing the repair tale | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md

<!-- sase:referenced-by:end -->
