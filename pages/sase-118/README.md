# Bead: sase-118 — Investigate sase-core 0.34 notification-store 5k load slowdown

[Bead Pages](../README.md) / sase-118

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.02--code` · **Size:** large
**Created:** 2026-09-15 10:55:29 EDT · **Closed:** 2026-09-22 12:03:38 EDT

## Description

Full CI perf-floors showed notification_store.synthetic_5k.notification_store_5k_load_snapshot medians rose about 21 percent after the sase-core 0.34 step between CI runs 34479600173 and 34594086333. This release-CI unblock only widens the SASE per-anchor floor to keep releases flowing; investigate in sase-core whether the load cost is intended or reducible.

---

\## Bug

- **Location:** `sase-core notification_store synthetic_5k load snapshot`

Compare tests/perf/baselines/phase7_regression_floor.json anchor notification_store.synthetic_5k.notification_store_5k_load_snapshot across CI runs 34479600173 and 34594086333; rerun just phase7-perf-check against core 0.34.x.

Full CI perf-floors consumed the old release headroom and can normalize a real core-side load regression if not investigated.

## Lineage

```mermaid
flowchart TD
    n0["sase-118: Investigate sase-core 0.34 notification-store 5k load slowdown [closed]"]
```
