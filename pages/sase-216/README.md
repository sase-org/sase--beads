# Bead: sase-216 — bob-plugins: stabilize nav-groups tree-index 30 ms CPU timing test under host load

[Bead Pages](../README.md) / sase-216

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** large
**Created:** 2026-12-19 09:08:16 EST

## Description

Proposed by phase sase-1yx.4.1.9 (forwarded on sase-1yx.4 note #32) in `gh:bobs-org/bob-plugins`. Investigate and stabilize the load-sensitive 30 ms CPU budget assertion without weakening real regression detection.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-nav-groups-tree-performance.cjs::tree_index_builds_8000_files_within_30ms`
- **Repro:** `npm test (under host load) vs npm run test:perf`

Failed once inside a full `npm test` run during `sase-1yx.4.1.9` with 39.78 ms best-of-5 CPU vs 30 ms budget (host load 47/41/37 on 64 CPUs), then passed 48/48 on an immediate `npm run test:perf` rerun on the unchanged tree.

## Lineage

```mermaid
flowchart TD
    n0["sase-216: bob-plugins: stabilize nav-groups tree-index 30 ms CPU timing test under host load [open]"]
```
