# Bead: sase-1yx.8.1.8.1.4 — Prove tale and epic delivery, progress and opt-in parent closure

[Bead Pages](../README.md) / [sase-1yx.8.1.8.1](sase-1yx.8.1.8.1.md) / sase-1yx.8.1.8.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.md) · **Assignee:** `sase-1yx.8.1.8.1.4` · **Size:** medium
**Created:** 2026-12-17 21:58:13 EST · **Closed:** 2026-12-18 03:42:56 EST
**Plan:** [202612/bob\_real\_mix\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_real_mix_exit_proofs.md)

## Description

plans: exercise #agent_plan gates, session settlement, two real child phases, opt-in close, withheld returns, non-Bob controls, rejection and cancellation.

## Notes

[2026-12-18T08:22:16Z · sase-1yx.8.1.8.1.4] PROPOSED FOLLOW-UP: Fix stale Request.size assertion in sase-bob/tests/test_harvest.py:177 and restore the 90% coverage gate — BOB_E2E_BIN= sase tool run check on clean sase-bob 0058519 (9790877d3d8b1a53a7e5f54488649ef1: 8 failed, 854 passed, 52 skipped, 87.92% coverage) and on our edited tree (58254204d9515d52616eb7b07262ad0c: 8 failed, 863 passed, 59 skipped, 87.95% coverage) both passed ruff check/format and mypy then failed on the exact same 8 plan/epic tests at Harness.claim_plan asserting request.size == "large" (AttributeError; witness 58d7efea5523e99e7addbf9775cbefd1). Also reported on sibling phases .1, .2, and .3; no existing task bead found by sase bead search.

[2026-12-18T08:24:20Z · sase-1yx.8.1.8.1.4] Plans proof verification on sase c3379ac976 (with bare-git external SDD store init fix in src/sase/sdd/_commit_bare_git.py and unit test in tests/test_sdd_initialization.py), sase-bob 0058519 (with _normalized_host_outcome fix in src/bob_sase/harvest.py, harvest unit tests in tests/test_harvest.py, real-mix #agent_plan suite in tests/e2e/real_sase_plans.py and tests/e2e/test_real_sase_plans.py, driver update in tests/e2e/real_sase_driver.py, and tests/e2e/README.md), sase-core 8203e7cd (pin 1185cadcd98db09adf8b8440192869423dfce309), debug bob 0.10.0+unstamped, sase-research-artifacts b9aecfc, and chezmoi 33012325. Verified in sase-bob: full just e2e -v passed (59 passed in 755.97s, incl. all 7 test_real_sase_plans.py cases covering tale delivery, plan rejection, epic delivery progress 0/2..2/2 + needs_you + opt-in parent close, non-opted-in control, withheld parent return, canceled epic, and land finalizer failed); BOB_E2E_BIN= sase tool run check (58254204d9515d52616eb7b07262ad0c) passed ruff check/format (103 files), mypy (37 source files), and 863 tests / 59 skipped with only the 8 clean-base tests/test_harvest.py Request.size failures recorded as PROPOSED FOLLOW-UP (87.95% coverage). Verified in sase: just fix, all lint/fmt/mypy (6937 + 111 files)/symvision/docs/validate checks passed; targeted pytest passed across sdd/bare_git/workspace_handler (288), workspace_provider (497 passed after 1 contention flake under parallel load), plan_approval/gate_wait (162), plan_gate/work_plan/gate_turn (147), bead work (491), and finalizers/monitor prepare (101). No --epic-symbol entries on sase-1yx.8.1.8.1.4. Routing full just check through prepared host completion (-f).

[2026-12-18T08:42:56Z · sase-1yx.8.1.8.1.4--mon] Closed by explicit `sase stitch create -B close` after create_commit landed 0e7365c36c ("fix(sdd): skip bare-git SDD init when external stores are configured"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1yx.8.1.8.1.4` if more work remains.

## Dependencies

- **Depends on:** [sase-1yx.8.1.8.1.3](sase-1yx.8.1.8.1.3.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1yx.8.1.8.1.5](sase-1yx.8.1.8.1.5.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.8.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.1.4.md) | [sase-1yx.8.1.8.1.4](sase-1yx.8.1.8.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0e7365c`](https://github.com/sase-org/sase/commit/0e7365c36cb5557ae154212a2b3466a8ab5cdca0) | fix(sdd): skip bare-git SDD init when external stores are configured | [sase-1yx.8.1.8.1.4](sase-1yx.8.1.8.1.4.md) | 2026-12-18 03:41:04 EST |
| sase-bob | [`sase-bob@2c41ee0`](https://github.com/bobs-org/sase-bob/commit/2c41ee0b23a289a9987f094086952072b2df6b74) | test(e2e): add #agent\_plan real-mix proofs and normalize host\_outcome | [sase-1yx.8.1.8.1.4](sase-1yx.8.1.8.1.4.md) | 2026-12-18 03:43:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.land][1] | Confirm unexplained planning turn delivered the exit proofs and inspect all delegated notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->
