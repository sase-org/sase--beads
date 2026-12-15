# Bead: sase-1w1.7 — Compare notification tab timestamps as instants

[Bead Pages](../README.md) / [sase-1w1](README.md) / sase-1w1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1i2.md) · **Assignee:** `sase-1w1.7` · **Size:** small
**Created:** 2026-11-29 14:32:04 EST · **Closed:** 2026-11-29 15:33:04 EST
**Plan:** [202611/athena\_notification\_storm\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)

## Description

tab_times: sase-core notifications/tabs.rs parses RFC3339 timestamps to instants in is_smaller and donation_wins, so -05:00 and +00:00 rows order correctly.

## Notes

[2026-11-29T20:24:23Z · sase-1w1.7] Before: mixed -05:00 and +00:00 notification timestamps could misstate oldest activity and tab color/icon selection by about 5 hours (the documented senders use both offsets). After installing this core change, remeasure with `sase tool run test -p sase_core oldest_activity_compares_mixed_offsets_as_instants` (expect pass). Full `sase tool run check` passed.

[2026-11-29T20:33:04Z · sase-1w1.7] Implemented instant-based timestamp comparisons for tab oldest activity and donation selection; mixed-offset and invalid-timestamp fallback regressions pass. Verified with sase tool run check. Epic-symbol check found no entries.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.7/README.md) | [sase-1w1.7](sase-1w1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b30da07`](https://github.com/sase-org/sase-core/commit/b30da07cdf6b1bf3c0d5740f4731a5d49e4dba05) | fix(notifications): compare tab timestamps as instants | [sase-1w1.7](sase-1w1.7.md) | 2026-11-29 15:35:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w1.7][1] | Need the phase scope, design file, and prior notes before completing this assigned bead | 3 |
| read-by | [agent:sase-1w1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.land/README.md

<!-- sase:referenced-by:end -->
