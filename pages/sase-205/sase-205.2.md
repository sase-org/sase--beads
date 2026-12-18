# Bead: sase-205.2 — Per-swarm research sharding, legacy split migration, and linked-scope sync

[Bead Pages](../README.md) / [sase-205](README.md) / sase-205.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o9.md) · **Assignee:** `sase-205.2` · **Size:** medium
**Created:** 2026-12-18 08:55:41 EST · **Closed:** 2026-12-18 13:05:24 EST
**Plan:** [202612/fix\_research\_agent\_pages.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_research_agent_pages.md)

## Description

sharding: map research.* runs to per-swarm research.<slug> publication hoods, normalize legacy outbox rows, split owner-local legacy snapshots safely on full and targeted publish, handle replay and linked requests, and verify migration and recovery with tests and docs.

## Notes

[2026-12-18T18:04:54Z · sase-205.2] PROPOSED FOLLOW-UP: Triage clean-base just check failures reproduced on HEAD a3d227422b: 9 staged-monitor tests still see null/missing tool_run_id (related existing task sase-1bi); tests/test_plan_validate.py expects "tale | epic" while the clean-base schema emits "tale | epic | legend". These 10 failures reproduce identically on the untouched tree and are outside sase-205.2.

[2026-12-18T18:05:24Z · sase-205.2] Implemented per-swarm research publication hoods, legacy snapshot splitting, and linked-scope reconciliation. `just fix` passed; 27 publication/inventory/replay tests passed. Full `just check` reported 67,281 passed, 18 skipped, 13 failed; three phase-specific stale assertions were updated and their suites now pass. The remaining 10 failures reproduced identically on clean HEAD a3d227422b (nine staged-monitor ToolRun failures related to existing sase-1bi, plus a stale plan schema expectation); recorded the follow-up on this phase.

## Dependencies

- **Depends on:** [sase-205.1](sase-205.1.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-205.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.2/README.md) | [sase-205.2](sase-205.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`685afa3`](https://github.com/sase-org/sase/commit/685afa31c6dd0caceaf9a4099f31673dfdf197b3) | feat(agents-sync): shard research publications by swarm | [sase-205.2](sase-205.2.md) | 2026-12-18 13:07:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-205.2][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.2/README.md

<!-- sase:referenced-by:end -->
