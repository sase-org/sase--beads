# Bead: sase-23k.1.5 — Burn per time bucket in the core

[Bead Pages](../README.md) / [sase-23k.1](sase-23k.1.md) / sase-23k.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23k.plan.md) · **Assignee:** `sase-23k.1.5` · **Size:** medium
**Created:** 2026-12-22 20:35:09 EST · **Closed:** 2026-12-22 23:42:05 EST
**Plan:** [202612/usage\_trend\_forecast.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_trend_forecast.md)

## Description

burn-bins: in sase-core, add burn per bucket to the usage bins so that the buckets add up to the range total.

## Notes

[2026-12-23T04:41:19Z · sase-23k.1.5] PROPOSED FOLLOW-UP: known flake sase-1vv recurred — agent_scan query_cache identical_revalidate_is_cheaper_than_cold_decode failed 2 of 5 full sase-core gates under load (warm 86.8ms vs cold 65.6ms) and passed alone; unrelated to this change. No new bead needed, only corroboration on sase-1vv.

[2026-12-23T04:41:38Z · sase-23k.1.5] For burn-strip (sase-23k.1.6): each entry of window["bins"] and of every bin_variants grid now has burned_percent (float, 0.0 when nothing burned, never negative). A rise lands in the bin of its later reading; a compacted hour lands in the bin of its hour start. Rounding noise such as 14 vs 14.000000000000002 no longer counts as burn, so "above zero draws at least one level" is safe.

[2026-12-23T04:42:05Z · sase-23k.1.5] sase-core: UsageStatsBinWire gains burned_percent. Hourly rollups and raw readings now each yield timestamped rises; burned_pp and the bins both add up those same rises, coarsen_bins sums them, and a refill from before the range burns in no bin. Rounding noise below 1e-9 points no longer counts as burn (Claude stores 14 and 14.000000000000002 for one reading). Old responses without the field still deserialize as 0. Verified: sase tool run check passed in sase-core on the final code (run 0af8c13cda26c871cb54d6edc2aa51a7), including 9 new tests for raw only, rollups only, mixed, several accounts, a reset on a bin edge, a refill before the range, a retracted reading, no history, and rounding noise. On a copy of athena live history, as stored and again after compacting to 1 day: 1200 grids each across 24 ranges, every grid equal to burned_pp.

## Dependencies

- **Depends on:** [sase-23k.1.1](sase-23k.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23k.1.6](sase-23k.1.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23k.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.5/README.md) | [sase-23k.1.5](sase-23k.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@2471ec6`](https://github.com/sase-org/sase-core/commit/2471ec66e99f585fb6885e2741cc435acaa02c98) | feat(provider-usage)!: report burn in each usage stats bin | [sase-23k.1.5](sase-23k.1.5.md) | 2026-12-22 23:42:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23k.1.5][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-23k.1.6][2] | Need what the core burn phase landed and which commit the pin must pass | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.6/README.md

<!-- sase:referenced-by:end -->
