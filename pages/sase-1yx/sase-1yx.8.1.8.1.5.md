# Bead: sase-1yx.8.1.8.1.5 — Compare both preview forms with dispatch and challenge every area store

[Bead Pages](../README.md) / [sase-1yx.8.1.8.1](sase-1yx.8.1.8.1.md) / sase-1yx.8.1.8.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.md) · **Assignee:** `sase-1yx.8.1.8.1.5` · **Size:** medium
**Created:** 2026-12-17 21:58:14 EST · **Closed:** 2026-12-18 05:11:41 EST
**Plan:** [202612/bob\_real\_mix\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_real_mix_exit_proofs.md)

## Description

routes: test mounted preview and area-check with debug Bob, real SASE inventory, fresh per-store visibility, eligibility refusals and vault byte comparisons.

## Notes

[2026-12-18T10:11:28Z · sase-1yx.8.1.8.1.5--1] PROPOSED FOLLOW-UP: sase-bob `sase tool run check` has 8 pre-existing tests/test_harvest.py failures (Request object has no attribute size at tests/test_harvest.py:177) plus the 90% coverage gate at 87.95%; all 8 reproduce identically on clean base commit c0a8372 with routes changes stashed; already tracked by sibling phase sase-1yx.8.1.8.1.1 follow-up note

[2026-12-18T10:11:41Z · sase-1yx.8.1.8.1.5--1] Routes proofs green: 4/4 tests in tests/e2e/test_real_sase_routes.py pass with debug bob 0.10.0 (preview parity both projects x3 modes, refusals, clean area-check, per-store matrix); ruff/format clean on routes files; epic-symbols clean. Pre-existing check failures (8 test_harvest Request.size errors + coverage gate) reproduce on clean base c0a8372 and recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [sase-1yx.8.1.8.1.4](sase-1yx.8.1.8.1.4.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1yx.8.1.8.1.6](sase-1yx.8.1.8.1.6.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.8.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.1.5.md) | [sase-1yx.8.1.8.1.5](sase-1yx.8.1.8.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@c0a8372`](https://github.com/bobs-org/sase-bob/commit/c0a837222377bb0f2e45998cf84a50069fd17f07) | test(e2e): add mounted preview and area-check real-mix proofs | [sase-1yx.8.1.8.1.5](sase-1yx.8.1.8.1.5.md) | 2026-12-18 04:00:14 EST |
| sase-bob | [`sase-bob@82167bd`](https://github.com/bobs-org/sase-bob/commit/82167bdf4bb02417fea2ab7cd620b37dc2c97e0a) | test(e2e): fix routes driver lint and verify mounted preview and area-check proofs | [sase-1yx.8.1.8.1.5](sase-1yx.8.1.8.1.5.md) | 2026-12-18 05:12:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.8.1.5--1][1] | Need the phase scope and design file | 3 |
| read-by | [agent:sase-1yx.8.1.land][2] | Confirm unexplained planning turn delivered the exit proofs and inspect all delegated notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.1.5.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->
