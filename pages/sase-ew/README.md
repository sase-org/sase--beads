# Bead: sase-ew — Investigate projection-backed bead reads

[Bead Pages](../README.md) / sase-ew

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-en.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-en.land.md) · **Size:** medium
**Created:** 2026-08-03 10:50:19 EDT · **Closed:** 2026-08-05 15:03:53 EDT

## Description

Deferred by epic bead sase-en in plans:202608/bead_show_speed.md; not caused by that epic. The current canonical event store is 8.6 MB while issues.jsonl is 3.0 MB. Fresh-process measurements on the integrated tree average 128.4 ms for sase_core_rs.bead_read_store versus 77.3 ms for bead_read_legacy_jsonl, making the projection read 1.66x faster. Scope: determine a correctness-safe freshness contract for preferring a projection, including mutation atomicity, drift detection, crash recovery, aliases/config validation, and fallback to canonical reduction; implement only if those invariants can be proven and regression-tested.

## Lineage

```mermaid
flowchart TD
    n0["sase-ew: Investigate projection-backed bead reads [closed]"]
```
