# Bead: sase-ft — Share the import-graph cache host-locally across ephemeral workspaces

[Bead Pages](../README.md) / sase-ft

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-fp.8.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.8.3/README.md) · **Size:** medium
**Created:** 2026-08-06 02:25:12 EDT · **Closed:** 2026-08-06 15:14:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-nr][1] | 'Share the import-graph cache host-locally across ephemeral workspaces' touches .pytest_cache layout across the same ephemeral sase_<N> workspaces, so whoever works this should check whether cross-workspace sharing of pytest state widens... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nr/README.md

<!-- sase:links:end -->

## Description

Every fresh ephemeral sase_<N> workspace pays a cold ~8.4s AST build for static import-graph selection because .pytest_cache/sase-selection/graph.json is per-workspace. A ${SASE_HOME}/test-selection/graph cache keyed by (path, size, mtime_ns) would make the first scoped check in a new workspace as cheap as the second first-run cost. Proposed by epic sase-fp's land phase (sase-fp.8.3), originally measured during sase-fp.1 (Static import-graph selection engine).

## Notes

[2026-08-06T19:14:06Z · uc] Backlog triage 2026-08-06 (master 25285417d), closed as one group. The owner asked for the seven highest-impact open tasks and for everything else to be closed with a reason; these nine are the epic sase-fp aftermath that improves an already-working lane rather than fixing broken behavior. Specifically: sase-ft (share the import-graph cache host-locally, ~8.4s once per fresh workspace), sase-fu (re-measure the depth-3 selection table — advisory only, the default is still depth 2), sase-fv (correlate CI failures with local selection manifests), sase-fw (attribute the escalation-rate delta to coverage contexts), sase-fx (coverage-contexts baseline beyond 14-day retention — degradation is graceful, it falls back to the static closure), sase-fz (lazy Pillow import to drop _setup-visual from two lanes), sase-g0 (32s whole-repo collect-only in the contract-manifest test, which now costs the full lane rather than the default scoped one), sase-g1 (a single 'gw22' xdist worker-crash node ID polluting the selection-health store — deletable by hand today), and sase-fg (88s of archive-scale dismissed-bundle setup, which the scoped lane only pays when selected). The one member of this class kept open is sase-g9, because a thin coverage baseline winning on mtime degrades selection ground truth and can therefore make a scoped check pass when it should fail — a correctness problem, not a cost one. Refile any of these individually with fresh measurements if the two-speed lane's cost or accuracy becomes an actual blocker.

## Lineage

```mermaid
flowchart TD
    n0["sase-ft: Share the import-graph cache host-locally across ephemeral workspaces [closed]"]
```
