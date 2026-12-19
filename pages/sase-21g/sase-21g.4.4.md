# Bead: sase-21g.4.4 — Prove the repaired transitions with persisted Bob notes

[Bead Pages](../README.md) / [sase-21g.4](sase-21g.4.md) / sase-21g.4.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21g.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.land.md) · **Assignee:** `sase-21g.4.4` · **Size:** medium
**Created:** 2026-12-19 13:44:41 EST · **Closed:** 2026-12-19 16:57:41 EST
**Plan:** [202612/repair\_approval\_observations.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_approval_observations.md)

## Description

replay: close the remaining coverage gaps in the source-backed Bob plan tests and rerun plan, gateway and grant replays with the repaired binding.

## Notes

[2026-12-19T21:57:41Z · sase-21g.4.4] Fixed waiting-lander inconclusive poll handling in sase-bob/src/bob_sase/harvest.py and updated real E2E replay harness/assertions in tests/test_harvest.py, tests/e2e/real_sase_plans.py, and tests/e2e/test_real_sase_plans.py. Verified after final edit in sase-bob (on sase bddc624aa0, sase-core b8e25f7b, bob-cli 0fd86da8, bob-plugins 9c9f9a50): sase tool run check (ruff check, ruff format --check 117 files, mypy 40 files, pytest 1232 passed/77 e2e skipped, 90.27% cov), just e2e tests/e2e/test_real_sase_plans.py (10 passed), and just e2e tests/e2e/test_real_sase_gateway.py (6 passed).

## Dependencies

- **Depends on:** [sase-21g.4.2](sase-21g.4.2.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [sase-21g.4.3](sase-21g.4.3.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21g.4.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.4/README.md) | [sase-21g.4.4](sase-21g.4.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@d22efce`](https://github.com/bobs-org/sase-bob/commit/d22efce038bf0f34d028ee8713460ef009eed5df) | fix(harvest): prove repaired plan transitions in real E2E replay | [sase-21g.4.4](sase-21g.4.4.md) | 2026-12-19 16:58:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21g.4.4][1] | Verify current phase bead state and notes before finishing verification | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.4/README.md

<!-- sase:referenced-by:end -->
