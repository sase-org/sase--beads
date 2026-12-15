# Bead: sase-11a — Re-budget the Python 3.13 test-cost CI lane

[Bead Pages](../README.md) / sase-11a

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.02--code` · **Size:** large
**Created:** 2026-09-15 11:01:28 EDT · **Closed:** 2026-10-26 13:51:00 EDT

## Description

Scheduled Full CI repeatedly times out the Python 3.13 test-cost lane at the old 90-minute ceiling. This unblock raises the workflow timeout to 150 minutes because the lane appears to need roughly two hours, but the durable fix is to re-budget, shard, or otherwise reduce the lane instead of relying on ever-growing headroom.

---

\## CI failure

- **Node:** `.github/workflows/ci.yml::test`

This is not intermittent: scheduled Full CI consistently times out the Python 3.13 test-cost leg at the 90-minute ceiling on master SHA 7420b8298 and later, with the suite about 73-74 percent complete at timeout and an extrapolated runtime near two hours. The 3.12 and 3.14 legs finish; only the heavier 3.13 cost lane has outgrown the old budget.

## Notes

[2026-10-26T17:51:00Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): DUPLICATE of sase-j0. The original failing node (.github/workflows/ci.yml::test 3.13 test-cost leg) is gone: 05c0e5886e moved test-cost to telemetry.yml and Full CI test (3.13) now runs just test (green in 40189680772). What remains is the test-cost lane itself being over its hard budgets (this bead's +1: 6703s vs 3250s tolerated) and cancelled at the Telemetry 180-min cap (runs 40213624649, 40332111568), which is the test-cost budget work tracked by the older, more corroborated sase-j0.

## +1 Evidence

> **+1** by `sase-xe.16.11.7.16.5.land` · 2026-09-15 15:55:50 EDT
> **Observed since:** 2026-09-15 15:49:46 EDT
>
> Independent evidence proposed by sase-xe.16.11.7.16.5.3: check-full run 20260915T170253Z completed 41,756 tests (21 skipped) but the test-cost hard-budget gate measured total_file_cpu_seconds=6703s versus 3250s tolerated, with multiple Ace/Textual/parser/YAML buckets over budget. This corroborates that the lane needs durable re-budgeting/sharding rather than more timeout headroom.

## Lineage

```mermaid
flowchart TD
    n0["sase-11a: Re-budget the Python 3.13 test-cost CI lane [closed]"]
```
