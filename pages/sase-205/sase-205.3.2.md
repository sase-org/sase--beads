# Bead: sase-205.3.2 — Preserve relationships and session history through refresh and stale replay

[Bead Pages](../README.md) / [sase-205.3](sase-205.3.md) / sase-205.3.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-205.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-205.land.md) · **Assignee:** `sase-205.3.2` · **Size:** medium
**Created:** 2026-12-18 13:38:20 EST · **Closed:** 2026-12-18 16:17:34 EST
**Plan:** [202612/finish\_research\_publication\_recovery.md](https://github.com/sase-org/sase--plans/blob/main/202612/finish_research_publication_recovery.md)

## Description

history: preserve migrated links and session commits, refuse ambiguous replay layouts and prove lossless backup recovery with real Git fixtures.

## Notes

[2026-12-18T21:17:17Z · sase-205.3.2--1] PROPOSED FOLLOW-UP: ambient check failures on unrelated files — test_plan_validate.py::test_failure_json_envelope_has_core_parity (KNOWN, witness 3f906658adcc29615cb75d74a6db3360) and test_axe_run_agent_runner_deferred_workspace_outcomes.py::test_repeat_stop_exits_before_workspace_claim_and_run_loop (FLAKY, possible owner sase-1f1); tool run bd793ece915fdc327915525262ed0b39 verdict no_new_failures; neither touches agents_sync publication files

[2026-12-18T21:17:34Z · sase-205.3.2--1] history phase verified: build_relationships retains resolved edges on timestamp-only refresh, preserves unresolved optional IDs, merges waits per-target; replay carries session lane histories, unions relationships/commit histories with conflict refusal, verifies every preserved run reached output, expands dotted selections, refuses ambiguous layouts/duplicates/moved identities. Focused suites green: test_publication_relationship_retention.py + test_publication_replay_recovery.py, 30 passed in 22.5s. Full check via sase tool run bd793ece915fdc327915525262ed0b39: 67373 passed, verdict no_new_failures (1 KNOWN plan_validate parity, 1 FLAKY deferred-workspace repeat-stop, both outside changed agents_sync files). epic-symbols clean; ancestors untouched.

## Dependencies

- **Blocks:** [sase-205.3.3](sase-205.3.3.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-205.3.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-205.3.2.md) | [sase-205.3.2](sase-205.3.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7be3405`](https://github.com/sase-org/sase/commit/7be3405f29807b49bec49a0247b4c21699bfbac6) | fix(agents-sync): preserve relationships and session history through replay recovery | [sase-205.3.2](sase-205.3.2.md) | 2026-12-18 15:14:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-205.3.3][1] | Check prior phase sase-205.3.2 notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.3.3/README.md

<!-- sase:referenced-by:end -->
