# Bead: sase-1yx.6.1.12.1.5 — Preserve history when the next generation starts

[Bead Pages](../README.md) / [sase-1yx.6.1.12.1](sase-1yx.6.1.12.1.md) / sase-1yx.6.1.12.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6.1.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.md) · **Assignee:** `sase-1yx.6.1.12.1.5` · **Size:** medium
**Created:** 2026-12-17 01:03:44 EST · **Closed:** 2026-12-17 06:23:17 EST
**Plan:** [202612/bob\_enforcement\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_enforcement_exit_proofs.md)

## Description

redo: request changes with debug Bob, repair the bridge's real bead link write, and prove unique successor, preserved return, one task link and forward progress under replay.

## Notes

[2026-12-17T11:23:17Z · sase-1yx.6.1.12.1.5--2] Fixed redo lineage race: normal draft/claim now skips redo generations so reactions repairs the derives-from edge. Verified: focused unit test passes, focused redo e2e passes, full source-backed e2e 33 passed. sase-bob check: lint clean (ruff+mypy after target_id rename and tick ignore fix); test coverage 89.32% below 90 gate (pre-existing 89.22% baseline, unrelated to redo). Revisions: SASE a83f102, sase-bob 7bca77a+dirty, sase-core 4d19cad, bob-cli cfd8810.

## Dependencies

- **Depends on:** [sase-1yx.6.1.12.1.4](sase-1yx.6.1.12.1.4.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1yx.6.1.12.1.6](sase-1yx.6.1.12.1.6.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.12.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.1.5.md) | [sase-1yx.6.1.12.1.5](sase-1yx.6.1.12.1.5.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@0cdcbf4`](https://github.com/bobs-org/sase-bob/commit/0cdcbf4ae245a760352a8e935173a8720d982f84) | fix(redo): repair canonical bead lineage writes | [sase-1yx.6.1.12.1.5](sase-1yx.6.1.12.1.5.md) | 2026-12-17 05:29:46 EST |
| sase-bob | [`sase-bob@7bca77a`](https://github.com/bobs-org/sase-bob/commit/7bca77a15f65fb79c38d3483314377430bb4fe59) | test: assert injected redo lineage interruption | [sase-1yx.6.1.12.1.5](sase-1yx.6.1.12.1.5.md) | 2026-12-17 05:55:49 EST |
| sase-bob | [`sase-bob@9c7c999`](https://github.com/bobs-org/sase-bob/commit/9c7c999cf61345c191c076ba10172cd1feea30c5) | fix(redo): keep redo generations on the lineage repair path | [sase-1yx.6.1.12.1.5](sase-1yx.6.1.12.1.5.md) | 2026-12-17 06:24:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.12.1.5--1][1] | Need the phase scope, design file, prior notes, and governing decisions before completing verification | 1 |
| read-by | [agent:sase-1yx.6.1.12.1.6][2] | Cite the existing coverage follow-up from the sibling phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.12.1.5.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.6/README.md

<!-- sase:referenced-by:end -->
