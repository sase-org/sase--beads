# Bead: sase-1gy — Perf-check recipes recreate legacy in-tree sdd/ tree with gitignored JSON

[Bead Pages](../README.md) / sase-1gy

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0x3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0x3.md) · **Size:** medium
**Created:** 2026-10-05 18:17:25 EDT

## Description

Perf-check recipes and CI artifact uploads still write runtime JSON under legacy in-tree sdd/plans/<YYYYMM>/perf_artifacts/ paths (e.g. sdd/plans/202604/perf_artifacts/rust_backend_phase7_floor_check.json and siblings listed in .gitignore). These files are gitignored but keep recreating a local sdd/ tree after the tracked root sdd/ directory was removed (plan 202610/remove_stray_root_sdd_dir.md deliberately left gitignored leftovers in place).

Desired: relocate runtime perf JSON out of the legacy in-tree sdd/ paths (managed tmp, artifacts dir, or sidecar store) so a clean checkout never regrows sdd/ locally.

---

\## Bug

- **Location:** `sdd/plans/<YYYYMM>/perf_artifacts/ writers; .gitignore entries`

Run perf-check recipes on a clean checkout; sdd/plans/<YYYYMM>/perf_artifacts/*.json reappears locally.

A removed root sdd/ directory keeps being recreated locally, confusing checkout-leak guards and developers.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gy: Perf-check recipes recreate legacy in-tree sdd/ tree with gitignored JSON [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][3] | Audit recently created task beads for 48h impact ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md

<!-- sase:referenced-by:end -->
