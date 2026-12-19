# Bead: sase-1yx.8.1.8.1.2 — Prove default and linker research delivery and refusal

[Bead Pages](../README.md) / [sase-1yx.8.1.8.1](sase-1yx.8.1.8.1.md) / sase-1yx.8.1.8.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.md) · **Assignee:** `sase-1yx.8.1.8.1.2` · **Size:** medium
**Created:** 2026-12-17 21:58:13 EST · **Closed:** 2026-12-17 23:49:25 EST
**Plan:** [202612/bob\_real\_mix\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_real_mix_exit_proofs.md)

## Description

research: drive #agent_research through both admission paths and the installed swarm. Verify binding, explicit registration, evidence, harvest and failed delivery against real stores.

## Notes

[2026-12-18T04:48:44Z · sase-1yx.8.1.8.1.2] PROPOSED FOLLOW-UP: Fix stale Request.size assertions in sase-bob/tests/test_harvest.py:176 — all 8 test_harvest failures (plus 87.92% coverage below 90%) reproduce identically on the clean base tree (HEAD 9fddcfb) via git stash (AttributeError: 'Request' object has no attribute 'size'; also noted on closed sibling phase sase-1yx.8.1.8.1.1, no existing task bead found).

[2026-12-18T04:49:25Z · sase-1yx.8.1.8.1.2] Research delivery/refusal proofs done: added default and linker #agent_research scenarios across approved-launch and gate admission plus 6 refusal cases in sase-bob tests/e2e/ (real_sase_research.py, test_real_sase_research.py, real_sase_driver.py, real_sase_sandbox.py, real_sase_completion.py, tests/e2e/README.md). Verified after final edit: ruff check, ruff format --check (99 files), mypy (37 source files), and full just e2e (49 passed, incl. 10/10 research, 2/2 completion, 3/3 sandbox). sase tool run check (BOB_E2E_BIN unset) blocked only by 8 pre-existing test_harvest Request.size AttributeError failures (87.92% coverage) identical on clean base HEAD 9fddcfb (recorded as PROPOSED FOLLOW-UP). No epic-symbol leftovers. Heads: sase bfccc249e8, core pin 1185cadc, sase-bob 9fddcfb, sase-research-artifacts b9aecfc.

## Dependencies

- **Depends on:** [sase-1yx.8.1.8.1.1](sase-1yx.8.1.8.1.1.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1yx.8.1.8.1.3](sase-1yx.8.1.8.1.3.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.8.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.8.1.2/README.md) | [sase-1yx.8.1.8.1.2](sase-1yx.8.1.8.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@208ceb2`](https://github.com/bobs-org/sase-bob/commit/208ceb20632b05fd29148de394401d592d7250a6) | feat(e2e): add default and linker research delivery and refusal proofs | [sase-1yx.8.1.8.1.2](sase-1yx.8.1.8.1.2.md) | 2026-12-17 23:50:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.8.1.2][1] | Check prior notes before closing phase bead | 3 |
| read-by | [agent:sase-1yx.8.1.land][2] | Confirm unexplained planning turn delivered the exit proofs and inspect all delegated notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.8.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->
