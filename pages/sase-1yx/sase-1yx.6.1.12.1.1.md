# Bead: sase-1yx.6.1.12.1.1 — Isolate a real dispatch from tag to launch gate

[Bead Pages](../README.md) / [sase-1yx.6.1.12.1](sase-1yx.6.1.12.1.md) / sase-1yx.6.1.12.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6.1.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.md) · **Assignee:** `sase-1yx.6.1.12.1.1` · **Size:** medium
**Created:** 2026-12-17 01:03:42 EST · **Closed:** 2026-12-17 02:09:07 EST
**Plan:** [202612/bob\_enforcement\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_enforcement_exit_proofs.md)

## Description

fixture: extend sase-bob e2e with an isolated source SASE project, debug Bob, persistent stores and one recording launch submitter. Prove a tagged task reaches a real gate.

## Notes

[2026-12-17T07:05:20Z · sase-1yx.6.1.12.1.1] PROPOSED FOLLOW-UP: Remove the unused type: ignore in src/bob_sase/tick.py:205; sase tool run check fails there on both this fixture branch and clean base b77e738, unrelated to the real-dispatch fixture.

[2026-12-17T07:09:07Z · sase-1yx.6.1.12.1.1] Implemented the isolated real-SASE dispatch fixture in sase-bob (working-tree changes against b77e738); SASE 0eee8fb87b, sase-core 744ecb78, and bob-cli 39a923f3 are unchanged. Full just e2e passed: 22 passed, 777 deselected. With BOB_E2E_BIN unset, sase tool run check passed Ruff and formatting but stopped at the pre-existing mypy unused-ignore in src/bob_sase/tick.py:205, reproduced on clean base b77e738; proposed follow-up is recorded above.

## Dependencies

- **Blocks:** [sase-1yx.6.1.12.1.2](sase-1yx.6.1.12.1.2.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1yx.6.1.12.1.3](sase-1yx.6.1.12.1.3.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.12.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.1/README.md) | [sase-1yx.6.1.12.1.1](sase-1yx.6.1.12.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@a269c44`](https://github.com/bobs-org/sase-bob/commit/a269c44dbac15dee5674d83e4e3882bf9a706fdf) | test(e2e): add source SASE dispatch fixture | [sase-1yx.6.1.12.1.1](sase-1yx.6.1.12.1.1.md) | 2026-12-17 02:11:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.12.1.1][1] | Confirm phase requirements, work notes, and recorded verification before closure | 2 |
| read-by | [agent:sase-1yx.6.1.12.1.3][2] | Need fixture phase close notes and landed work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.3/README.md

<!-- sase:referenced-by:end -->
