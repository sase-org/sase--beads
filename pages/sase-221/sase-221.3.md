# Bead: sase-221.3 — sase axe batch list/cancel and recovery timestamp backfill fix

[Bead Pages](../README.md) / [sase-221](README.md) / sase-221.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7h.plan.md) · **Assignee:** `sase-221.3` · **Size:** medium
**Created:** 2026-12-21 11:57:04 EST
**Plan:** [202612/toobig\_split\_unwedge.md](https://github.com/sase-org/sase--plans/blob/main/202612/toobig_split_unwedge.md)

## Description

batch-cli: add sase axe batch list and cancel over the existing chop-batch store and cancel_chop_batches_for_clan, flagging stale-code coordinators, and fix the ordinary-recovery history backfill that writes garbled artifacts timestamps.

## Notes

[2026-12-21T18:15:27Z · sase-221.3--1] PROPOSED FOLLOW-UP: Pre-existing symvision unused-public warnings in 4 untouched files surface once stale 221.3 epic-symbol row is removed; they reproduce without this phase edits

## Dependencies

- **Depends on:** [sase-221.2](sase-221.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-221.6](sase-221.6.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-221.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-221.3.md) | [sase-221.3](sase-221.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f533b0b`](https://github.com/sase-org/sase/commit/f533b0bd820cf9634feba1e4b20abf68c69b9297) | feat(axe): add batch list/cancel commands and fix recovery backfill timestamps | [sase-221.3](sase-221.3.md) | 2026-12-21 12:45:08 EST |
| sase | [`ab5dfd5`](https://github.com/sase-org/sase/commit/ab5dfd5793bea5103f1b008892f921b9528b1f05) | fix(axe): clear stale epic-symbol row, privatize batch\_cli helpers, fix test timestamps | [sase-221.3](sase-221.3.md) | 2026-12-21 13:21:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-221.2][1] | check sibling phase scope for overlap | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-221.2/README.md

<!-- sase:referenced-by:end -->
