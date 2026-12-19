# Bead: sase-1yx.8.1.8.1.6 — Prove private data stays out of public stores and shared output

[Bead Pages](../README.md) / [sase-1yx.8.1.8.1](sase-1yx.8.1.8.1.md) / sase-1yx.8.1.8.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.md) · **Assignee:** `sase-1yx.8.1.8.1.6` · **Size:** medium
**Created:** 2026-12-17 21:58:14 EST · **Closed:** 2026-12-18 07:23:28 EST
**Plan:** [202612/bob\_real\_mix\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_real_mix_exit_proofs.md)

## Description

privacy: drive all three modes and redo through the mixed sandbox, scan all output surfaces, prove refusal of public fallback and repair any proven in-scope leak.

## Notes

[2026-12-18T12:22:51Z · sase-1yx.8.1.8.1.6--1] PROPOSED FOLLOW-UP: Fix the Bob plan-harvest test/model mismatch — tests/test_harvest.py::Harness.claim_plan expects Request.size == "large", but Request has no size; all 8 plan-harvest failures reproduce on a detached clean-base worktree. The guarded Bob check reports 863 passed, 8 failed, 63 skipped, and 87.94% coverage against the 90% gate.

[2026-12-18T12:23:28Z · sase-1yx.8.1.8.1.6--1] Privacy proof passed: mixed-store privacy e2e (1 passed), Bob focused gate/API tests (99 passed), SASE guarded check (tool run 8206b80c9f949634a7b5fdf2a1074532 succeeded). Bob guarded check is formatter-clean but reports 8 plan-harvest failures and 87.94% coverage; all 8 failures reproduce on the detached clean base and are recorded as PROPOSED FOLLOW-UP. Epic-symbol check found no entries.

## Dependencies

- **Depends on:** [sase-1yx.8.1.8.1.5](sase-1yx.8.1.8.1.5.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.8.1.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.1.6.md) | [sase-1yx.8.1.8.1.6](sase-1yx.8.1.8.1.6.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d730778`](https://github.com/sase-org/sase/commit/d730778bb82cbe3b34778e7df92c61e5c9f5f67f) | fix(bead): redact Bob task titles from launch output | [sase-1yx.8.1.8.1.6](sase-1yx.8.1.8.1.6.md) | 2026-12-18 05:57:20 EST |
| sase-bob | [`sase-bob@0f16819`](https://github.com/bobs-org/sase-bob/commit/0f168191b77ae7fb7f57e30f978cf21a8a55a55b) | test(e2e): prove mixed-store privacy isolation | [sase-1yx.8.1.8.1.6](sase-1yx.8.1.8.1.6.md) | 2026-12-18 05:59:17 EST |
| sase | [`f3c0e1a`](https://github.com/sase-org/sase/commit/f3c0e1ad8917c8b1e726f41e581044b5e9d9b283) | fix(privacy): redact Bob task titles from CLI output | [sase-1yx.8.1.8.1.6](sase-1yx.8.1.8.1.6.md) | 2026-12-18 07:25:58 EST |
| sase-bob | [`sase-bob@b07d145`](https://github.com/bobs-org/sase-bob/commit/b07d14517c7454b542bf7bab56c744a5ce28d484) | fix(privacy): prove mixed-store data isolation | [sase-1yx.8.1.8.1.6](sase-1yx.8.1.8.1.6.md) | 2026-12-18 07:28:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.8.1.6--1][1] | Need the phase scope, design file, decisions, and prior notes before completing remaining work | 2 |
| read-by | [agent:sase-1yx.8.1.land][2] | Confirm unexplained planning turn delivered the exit proofs and inspect all delegated notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.1.6.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->
