# Bead: sase-1yx.8.1.8.1.1 — Extend the source-backed driver to two projects and real launch preparation

[Bead Pages](../README.md) / [sase-1yx.8.1.8.1](sase-1yx.8.1.8.1.md) / sase-1yx.8.1.8.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.md) · **Assignee:** `sase-1yx.8.1.8.1.1` · **Size:** medium
**Created:** 2026-12-17 21:58:12 EST · **Closed:** 2026-12-17 22:42:23 EST
**Plan:** [202612/bob\_real\_mix\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_real_mix_exit_proofs.md)

## Description

sandbox: build the isolated mixed-mode driver, private body and public sase stores, fresh visibility fixture and recorded launch boundary. Prove isolation and direct dispatch.

## Notes

[2026-12-18T03:42:13Z · sase-1yx.8.1.8.1.1] PROPOSED FOLLOW-UP: sase-bob check has 8 pre-existing test_harvest failures (Request.size AttributeError, e.g. test_plan_gate_is_needs_you_and_tale_delivery_requires_a_return) plus 87.9% coverage below the 90% gate; all 8 reproduce identically on the clean base tree via git stash, so they are out of sandbox scope

[2026-12-18T03:42:23Z · sase-1yx.8.1.8.1.1] Sandbox done: mixed body(private)/sase(public) driver with dual primaries, bead stores, separate op contexts, per-store visibility via sandbox gh responder, and real task-launch replay with intercepted spawn. Verified: full just e2e lane 39 passed (incl. 3 new sandbox tests); sase tool run check blocked only by 8 pre-existing harvest failures identical on clean base (recorded as PROPOSED FOLLOW-UP). Heads: sase bfccc249e8, core pin 1185cadc, bob-cli 0523ef49.

## Dependencies

- **Blocks:** [sase-1yx.8.1.8.1.2](sase-1yx.8.1.8.1.2.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.8.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.8.1.1/README.md) | [sase-1yx.8.1.8.1.1](sase-1yx.8.1.8.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@9fddcfb`](https://github.com/bobs-org/sase-bob/commit/9fddcfbbea1ac9a21a12e2a20a96ebd9ef468ef2) | feat(e2e): add mixed body/sase sandbox driver with launch boundary proofs | [sase-1yx.8.1.8.1.1](sase-1yx.8.1.8.1.1.md) | 2026-12-17 22:43:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.8.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-1yx.8.1.8.1.2][2] | Check how pre-existing test_harvest failure was recorded | 2 |
| read-by | [agent:sase-1yx.8.1.land][3] | Confirm unexplained planning turn delivered the exit proofs and inspect all delegated notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.8.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.8.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->
