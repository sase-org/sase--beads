# Bead: sase-w7 — test\_waiter\_reclaims\_stale\_live\_holder times out while labeling the holder stale-heartbeat

[Bead Pages](../README.md) / sase-w7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.j.f0--code` · **Size:** large
**Created:** 2026-09-03 16:34:44 EDT · **Closed:** 2026-09-06 15:03:04 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-qp][1] | closed flake about suite-gate reclaim timing; this node is the opposite stale-live-holder reclaim path |
| related | [bead:sase-x4][2] | deterministic failing test of the same stale-live-holder reclaim path (test_waiter_reclaims_stale_live_holder); fixing that reclaim would unwedge symptom (b) here |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qp/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x4/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/test_suite_gate_reclaim.py::test_waiter_reclaims_stale_live_holder`

The waiter is supposed to reclaim a live holder whose heartbeat is stale (`stale_timeout=0.05` after a 0.12s wait). Instead it times out after 5s reporting the holder as `stale-heartbeat` but still occupying both tokens. Failed in the scoped `just check` lane and again in an isolated `just test` rerun of the same node on this tree; no pass observed. Not the closed flake `sase-qp` (that was `test_fresh_heartbeat_is_not_reclaimed` under starvation, retired 2026-08-24).

---

\## CI failure

- **Node:** `tests/test_suite_gate_reclaim.py::test_waiter_reclaims_stale_live_holder`

Failed in just check and again on an isolated just test rerun of the same node on this tree; no pass observed. The waiter reports the child holder as stale-heartbeat but never reclaims its two tokens within 5s. Distinct from closed flake sase-qp (test_fresh_heartbeat_is_not_reclaimed).

## Lineage

```mermaid
flowchart TD
    n0["sase-w7: test_waiter_reclaims_stale_live_holder times out while labeling the holder stale-heartbeat [closed]"]
```
