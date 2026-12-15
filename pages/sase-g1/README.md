# Bead: sase-g1 — Full-run failure recorder must drop xdist worker-crash node IDs

[Bead Pages](../README.md) / sase-g1

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-fp.8.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.8.3/README.md) · **Size:** small
**Created:** 2026-08-06 02:36:38 EDT · **Closed:** 2026-08-06 15:14:06 EDT

## Description

FullRunFailureRecorder (tests/_test_selection_health.py and its pytest plugin) records pytest node IDs from failure reports without validating that they resolve to a real repo test path. When an xdist worker crashes, pytest can emit a CollectReport whose nodeid is the bare worker ID (e.g. 'gw22') rather than a test path. The selection-health store at HEAD holds exactly such a 'gw22' entry, which find_false_negatives then treated as an excluded test file and reported as a false negative -- corrupting the metric with a non-test artifact. FullRunFailureRecorder should filter out (or the correlator should ignore) any recorded node ID that does not resolve to an actual repo test path. Proposed by epic sase-fp's land phase (sase-fp.8.3); discovered during sase-fp.8.2 (Change-scoped false-negative correlation).

## Notes

[2026-08-06T19:14:06Z · uc] Backlog triage 2026-08-06 (master 25285417d), closed as one group. The owner asked for the seven highest-impact open tasks and for everything else to be closed with a reason; these nine are the epic sase-fp aftermath that improves an already-working lane rather than fixing broken behavior. Specifically: sase-ft (share the import-graph cache host-locally, ~8.4s once per fresh workspace), sase-fu (re-measure the depth-3 selection table — advisory only, the default is still depth 2), sase-fv (correlate CI failures with local selection manifests), sase-fw (attribute the escalation-rate delta to coverage contexts), sase-fx (coverage-contexts baseline beyond 14-day retention — degradation is graceful, it falls back to the static closure), sase-fz (lazy Pillow import to drop _setup-visual from two lanes), sase-g0 (32s whole-repo collect-only in the contract-manifest test, which now costs the full lane rather than the default scoped one), sase-g1 (a single 'gw22' xdist worker-crash node ID polluting the selection-health store — deletable by hand today), and sase-fg (88s of archive-scale dismissed-bundle setup, which the scoped lane only pays when selected). The one member of this class kept open is sase-g9, because a thin coverage baseline winning on mtime degrades selection ground truth and can therefore make a scoped check pass when it should fail — a correctness problem, not a cost one. Refile any of these individually with fresh measurements if the two-speed lane's cost or accuracy becomes an actual blocker.

## Lineage

```mermaid
flowchart TD
    n0["sase-g1: Full-run failure recorder must drop xdist worker-crash node IDs [closed]"]
```
