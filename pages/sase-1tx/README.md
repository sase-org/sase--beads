# Bead: sase-1tx — Idle TUI accumulates NotificationPlusOne objects (16k-22k -\> 28.5k live over 2 h)

[Bead Pages](../README.md) / sase-1tx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1t3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t3.land/README.md) · **Size:** large
**Created:** 2026-11-18 22:29:40 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1nc][1] | Notification +1 growth adds to the chronic gen-2 heap sase-1nc tracks |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nc/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/core/notification_store_wire.py:NotificationPlusOne construction; TUI notification inbox owners`

`sase.notifications.models.NotificationPlusOne` (built in `src/sase/core/notification_store_wire.py:279`) keeps growing in an idle TUI. The sase-1t3.9 post-storm GC census (note #5 on sase-1t3.9 and the ranked list in sase-1t3 note #4, item 7) recorded:

- 22,368 live (1.07 MB) at 10 min (instance d5ac2b89, `~/.sase/perf/sase-1t3.9/gc_census_20261117T111640Z`).
- 16,212 at about 65 min on a second soak (2e14b925).
- 28,547 live (1.37 MB) at 2 h idle (instance 39893a35, `gc_census_20261117T145641Z`), alongside 8,454 live `Notification` objects.

Notification +1s are append-only and the same sender may repeat (see the dataclass docstring), so a notification row that is +1'd on every recurrence keeps a list that grows without bound. Every notification snapshot the TUI keeps (inbox model, modal caches, wire conversions) retains the full history. The bead-touch, artifact-read, and memory-read lanes were bounded in sase-1t3.11; notifications were outside that phase's scope.

Investigate first. Identify which TUI owner keeps these objects alive (`SASE_TUI_GC_CENSUS=1` with the census watchlist, or `gc.get_referrers` on a sample) and which senders produce long +1 tails (`jq` over the notification store). Then bound retention: cap or compact stored +1 entries per row, or project only a count plus the latest N for list paint and hydrate the full list for the selected row only.


Idle long-lived TUI sessions accumulate notification +1 objects at about 6k per hour, adding to the chronic heap and gen-2 GC work tracked in sase-1nc. The store payload and parse cost for heavily +1'd notification rows grow without bound.

## Notes

[2026-11-20T12:48:32Z · sase-1tz.2.1.land] Evidence from heap_retainers phase sase-1tz.2.1.10 (relayed by the sase-1tz.2.1 lander from its note #4): NotificationPlusOne ranked top TUI-owned retainer in the controlled athena census (12,052 live, 0.58 MB). The store already caps +1 tails at 500 per row (sase-core NOTIFICATION_PLUS_ONE_MAX_ENTRIES, overflow folded into plus_ones_dropped). Remaining TUI work is a boundary compaction: keep the latest K +1s per row in the TUI copy, fold the remainder into plus_ones_dropped so plus_one_count stays truthful, and hydrate the full list only for the row open in the notification modal. That needs a modal UX decision first (what the modal shows for folded +1s); heap_retainers did not make it.

## Lineage

```mermaid
flowchart TD
    n0["sase-1tx: Idle TUI accumulates NotificationPlusOne objects (16k-22k -&gt; 28.5k live over 2 h) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.grk][1] | Need full evidence for highest-impact candidate real-bug task beads | 1 |
| read-by | [agent:sase-1tz.2.1.10][2] | heap_retainers candidate check | 2 |
| read-by | [agent:sase-1tz.2.1.land][3] | Land sase-1tz.2.1: check coordination bead status | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.2.1.10/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md

<!-- sase:referenced-by:end -->
