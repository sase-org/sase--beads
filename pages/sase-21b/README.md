# Bead: sase-21b — sase-bob: reconcile manual-bind agent notes across re-arms and surface run-key mismatch counts

[Bead Pages](../README.md) / sase-21b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** medium
**Created:** 2026-12-19 09:16:48 EST

## Description

Proposed by phase sase-1yx.5 (rollout-2, note #3). After epic re-arms, running manual notes point at earlier run keys while named lookup returns a different run, so harvest silently skips them with no mismatch counter.

---

\## Feature proposal

Surface aggregate run-key mismatch counts for skipped manual-bind notes in `sase bob dispatch status` / `refresh` and reconcile across authoritative re-arm lineage without crediting an unrelated run or downgrading a live land agent.

Discovered during rollout-2 live verification; rollout phases are operational gates, not code-feature phases.

## Lineage

```mermaid
flowchart TD
    n0["sase-21b: sase-bob: reconcile manual-bind agent notes across re-arms and surface run-key mismatch counts [open]"]
```
