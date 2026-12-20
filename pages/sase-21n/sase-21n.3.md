# Bead: sase-21n.3 — Main viewport Context protection, non-sticky j/k landing, and Pilot verification

[Bead Pages](../README.md) / [sase-21n](README.md) / sase-21n.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7b.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7b.plan.md) · **Assignee:** `sase-21n.3` · **Size:** medium
**Created:** 2026-12-19 15:02:05 EST · **Closed:** 2026-12-19 19:39:42 EST
**Plan:** [202612/main\_deck\_fast\_plans\_and\_decisions.md](https://github.com/sase-org/sase--plans/blob/main/202612/main_deck_fast_plans_and_decisions.md)

## Description

viewport-landing: Fix `spread_block_card` fallthrough while keeping explicit block navigation working, keep `_MainContextLanding` armed until `plan-bead` and `questions` settle, add non-sticky `Context` landing on `j`/`k` for unsettled stopped rows across initial delivery and mode redecisions, update `docs/reference/tui/agents-main-deck.md`, add headless `_DetailApp` settlement and perf guardrail tests, and verify visual snapshots.

## Notes

[2026-12-20T00:39:05Z · sase-21n.3] PROPOSED FOLLOW-UP: Track the existing clean-base Symvision external sase-bob drift, citing sase-21n.1 note #2; this check reports the same unresolved bead_binding.py and approved_launch.py pragma symbols.

[2026-12-20T00:39:42Z · sase-21n.3] Implemented blockless preferred-card protection, non-sticky j/k Context landing, and lane-settlement guard. 29 focused Pilot tests, startup import budget, 23 visual snapshots, and Agents key-latency benchmark pass. just check has only the pre-existing clean-base Symvision drift, recorded in PROPOSED FOLLOW-UP and sase-21n.1 note #2.

## Dependencies

- **Depends on:** [sase-21n.1](sase-21n.1.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [sase-21n.2](sase-21n.2.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21n.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21n.3/README.md) | [sase-21n.3](sase-21n.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4974a9c`](https://github.com/sase-org/sase/commit/4974a9c14f559cbac35eb13a5e01d8187ee481db) | feat(tui): protect Context landing and block navigation | [sase-21n.3](sase-21n.3.md) | 2026-12-19 19:44:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21n.3][1] | Need the phase scope, design file, and prior notes before continuing assigned work | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21n.3/README.md

<!-- sase:referenced-by:end -->
