# Bead: sase-dx — Stabilize the Artifacts navigation p95 benchmark

[Bead Pages](../README.md) / sase-dx

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-dd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-dd.land/README.md)
**Created:** 2026-08-01 14:39:45 EDT · **Closed:** 2026-08-02 11:48:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-lx][1] | same class of finding (an ACE navigation p95 benchmark exceeding its budget) for the Artifacts j/k scenario at the 16 ms budget; closed as canceled ('Let this slide for now.') on 2026-08-02. Its shape was outlier p95 over a low median; t... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lx/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-dd.7. The Artifacts j/k benchmark exceeded the 16 ms p95 budget in two verification runs on different actions despite low medians, while two fresh standalone runs passed. Investigate scheduler and renderer outliers, make the measurement robust without weakening the user-visible latency budget, and preserve coverage for both Beads and Files navigation paths.

## Lineage

```mermaid
flowchart TD
    n0["sase-dx: Stabilize the Artifacts navigation p95 benchmark [closed]"]
```
