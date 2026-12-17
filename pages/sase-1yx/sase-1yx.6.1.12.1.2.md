# Bead: sase-1yx.6.1.12.1.2 — Exercise both close paths before and after a return

[Bead Pages](../README.md) / [sase-1yx.6.1.12.1](sase-1yx.6.1.12.1.md) / sase-1yx.6.1.12.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6.1.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.md) · **Assignee:** `sase-1yx.6.1.12.1.2` · **Size:** medium
**Created:** 2026-12-17 01:03:43 EST · **Closed:** 2026-12-17 03:05:43 EST
**Plan:** [202612/bob\_enforcement\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_enforcement_exit_proofs.md)

## Description

close: prove the real bead close and final submit CLIs reject a stamped Bob task until bead return succeeds. Provide reusable return and close helpers.

## Notes

[2026-12-17T07:23:16Z · sase-1yx.6.1.12.1.2] Investigated close scope: 1.1 fixture landed as a269c44 in sase-bob; RealSaseWorld uses enforcement.enabled=False by default, close proofs need enforcement True. Need to implement test_real_sase_close.py with enforced draft, close_requires_return stamp, worker pickup via store API, real CLI close/final-submit refusals (exit 2), return then close success, plus reusable finish helper. Staged monitor 3zkd04 runs SASE venv reinstall; follow-up must cd to sase-bob for install-venv and cargo build bob in bob-cli checkout, then implement and run e2e.

[2026-12-17T08:05:43Z · sase-1yx.6.1.12.1.2] Implemented enforced close/return proofs in sase-bob tests/e2e (real_sase_close_helpers.py with reusable finish_worker_bead, real_sase_driver mode close, test_real_sase_close.py). Verified: focused close test PASSED; full just e2e 23 passed, 777 deselected; ordinary pytest 777 passed, 23 skipped. sase tool run check stops at pre-existing mypy unused-ignore src/bob_sase/tick.py:205 (file untouched, last changed b77e738; same failure 1.1 reproduced on clean base) - does not block closure. Revisions: SASE 0eee8fb87b, sase-core 744ecb78, bob-cli d470fed8, sase-bob a269c44 plus e2e-only working tree. Debug bob built from bob-cli checkout via shared cargo target dir.

## Dependencies

- **Depends on:** [sase-1yx.6.1.12.1.1](sase-1yx.6.1.12.1.1.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1yx.6.1.12.1.4](sase-1yx.6.1.12.1.4.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.12.1.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.1.2.md) | [sase-1yx.6.1.12.1.2](sase-1yx.6.1.12.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@56e59ab`](https://github.com/bobs-org/sase-bob/commit/56e59abcb61cd8763df0ca31017ca762402d6396) | test(e2e): add enforced close and return proofs | [sase-1yx.6.1.12.1.2](sase-1yx.6.1.12.1.2.md) | 2026-12-17 03:10:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.12.1.3][1] | Need close phase status so authority can proceed independently | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.3/README.md

<!-- sase:referenced-by:end -->
