# Bead: sase-1x4.3 — Python facade, escalation config section, and floor facts

[Bead Pages](../README.md) / [sase-1x4](README.md) / sase-1x4.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6f.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6f.plan.md) · **Assignee:** `sase-1x4.3` · **Size:** medium
**Created:** 2026-12-11 20:38:04 EST · **Closed:** 2026-12-11 23:13:17 EST
**Plan:** [202612/escalation\_floors.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md)

## Description

floor-facts-config: add the Python facade, the permanent escalation config section and schema, model-fact gathering from agent metadata, the escalation lineage field, and the pinned-model launch fact; switch the hijack adapter and move the sase-core pin.

## Notes

[2026-12-12T04:13:17Z · sase-1x4.3] Implemented the Python facade, escalation config/schema and docs, launch facts, pinned-root fact, durable lineage, hijack top-model/rung integration, and core pin through fae916ff. Verified 57 focused tests, sase tool run check (64,594 passed), ratchet-core-revision --check, and no remaining phase epic symbols.

## Dependencies

- **Depends on:** [sase-1x4.1](sase-1x4.1.md) ✓ · ⧖ 2026-12-11
- **Blocks:** [sase-1x4.4](sase-1x4.4.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.3/README.md) | [sase-1x4.3](sase-1x4.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3d128d1`](https://github.com/sase-org/sase/commit/3d128d1af4f661bcaab7fb41bf960864d1d12299) | feat(escalation): add Python floor facts and config | [sase-1x4.3](sase-1x4.3.md) | 2026-12-11 23:15:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.3][1] | Need the epic phase roster and notes to assign the staged public helpers to their intended consumer phase | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.3/README.md

<!-- sase:referenced-by:end -->
