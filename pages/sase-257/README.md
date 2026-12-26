# Bead: sase-257 — sase stats project counts plans from the plan store's checked-out HEAD, not its remote default branch

[Bead Pages](../README.md) / sase-257

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-255.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.sase-255.final/README.md) · **Size:** medium
**Created:** 2026-12-26 17:23:34 EST

## Description

Plan counts in `sase stats project` are read from the plan store clone's checked-out `HEAD`, so a plan store that has fetched but not pulled reports too few plans.

Root cause: `project_stats/plans.rs` builds the separate-repo plan spec with `ref_candidates: ["HEAD"]`. Prefer the remote-tracking default branch and keep `HEAD` as the last resort for local-only stores. The commit-count half of this problem is bead sase-255; this is the sase-core half for plans.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/project_stats/plans.rs (separate-repo plan store spec)`

Read `crates/sase_core/src/project_stats/plans.rs` (plan store spec, `ref_candidates: vec!["HEAD"]`). Put a plan store clone behind its `origin/<default>` by one commit that adds a plan, then run `sase stats project`: the plan is missing. Researcher cld found 1 of 12 plan stores on athena behind its remote on 2026-12-26.


Plan totals can be too low

## Lineage

```mermaid
flowchart TD
    n0["sase-257: sase stats project counts plans from the plan store's checked-out HEAD, not its remote default branch [open]"]
```
