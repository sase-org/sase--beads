# Bead: sase-21a — sase-bob: expose durable baseline\_taken\_at indicator and manual-refresh counts in sase bob dispatch status

[Bead Pages](../README.md) / sase-21a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:16:25 EST

## Description

Proposed by phase sase-1yx.5 (rollout-2, note #2). Verified in `sase-bob/src/bob_sase/ledger/store.py` that `baseline_taken_at()` is persisted in ledger metadata but not surfaced in `sase bob dispatch status`.

---

\## Feature proposal

Surface `baseline_taken` (boolean or timestamp from ledger `meta.baseline_taken_at`) in `sase bob dispatch status` (text and JSON), and distinguish manual-bind `refreshed` counts from dispatch `harvested` counts in operator status output.

Discovered during rollout-2 live verification; rollout phases do not make feature code changes to `sase-bob`.

## Lineage

```mermaid
flowchart TD
    n0["sase-21a: sase-bob: expose durable baseline_taken_at indicator and manual-refresh counts in sase bob dispatch status [open]"]
```
