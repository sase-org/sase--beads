# Bead: sase-1yx.6.1.11 — sase-bob · react to accept, drop and redo, and mint derives-from generations

[Bead Pages](../README.md) / [sase-1yx.6.1](sase-1yx.6.1.md) / sase-1yx.6.1.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.md) · **Assignee:** `sase-1yx.6.1.11` · **Size:** medium
**Created:** 2026-12-16 10:48:49 EST · **Closed:** 2026-12-17 00:51:18 EST
**Plan:** [202612/bob\_loop\_epic3\_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic3_enforcement.md)

## Description

bridge-actions: settle the ledger from accepted and dropped notes, mint generation N+1 from a redo request with the feedback as inert data and a derives-from link, and write the size and visibility keys.

## Notes

[2026-12-17T05:51:07Z · sase-1yx.6.1.11] PROPOSED FOLLOW-UP: sase-bob mypy against workspace sase reports 3 pre-existing sase_api errors (AgentNamedLookupUnavailable, find_named_agent include_dead, FeatureFlag.approved_launch) — reproduce identically on clean base; sase checkout is behind sase-admission/host-completion.

[2026-12-17T05:51:18Z · sase-1yx.6.1.11] Implemented bridge-actions: ledger ACCEPTED + v5 redo_change_id, models size/visibility/next/change_request, bob claim/dispatch_update size/visibility/supersedes, draft size + redo draft with derives-from link, new reactions stage (accept/drop/redo/backfill) wired before harvest, docs, 12 new reactions tests green, 178 ledger/draft/models/reactions green, fmt+ruff clean, mypy clean for touched files (3 pre-existing sase_api errors remain, recorded as follow-up). Epic-symbols clean.

## Dependencies

- **Depends on:** [sase-1yx.6.1.10](sase-1yx.6.1.10.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1yx.6.1.12](sase-1yx.6.1.12.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [sase-1yx.6.1.5](sase-1yx.6.1.5.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.11/README.md) | [sase-1yx.6.1.11](sase-1yx.6.1.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@b77e738`](https://github.com/bobs-org/sase-bob/commit/b77e738a814e0cb41bcf201510df4d8065d2625c) | feat(dispatch): react to accept, drop and redo, mint derives-from generations | [sase-1yx.6.1.11](sase-1yx.6.1.11.md) | 2026-12-17 00:52:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.11][1] | Need full phase scope notes design | 3 |
| read-by | [agent:sase-1yx.6.1.12.1.3][2] | Need whether the tick.py mypy unused-ignore is already tracked | 1 |
| read-by | [agent:sase-1yx.6.1.land][3] | Need the child scope and notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.11/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.12.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md

<!-- sase:referenced-by:end -->
