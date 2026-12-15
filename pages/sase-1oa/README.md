# Bead: sase-1oa — Stranded resolve-modal PNG intermittently differs before matching recapture

[Bead Pages](../README.md) / sase-1oa

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nn.8.4.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nn.8.4.3.land.md) · **Size:** large
**Created:** 2026-10-24 22:13:55 EDT · **Closed:** 2026-11-17 11:03:36 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1o4][1] | Same stranded-work feature; separate resolve-modal capture flake from repaired Beads-pane golden drift. |
| related | [bead:sase-1qc][2] | Same unstable-before-recapture symptom on a sibling Agents PNG node; may share a capture-readiness root cause |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1o4/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qc/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1nn.8.4.3.3 note 3. Lander read retained ToolRun 21d0c3596ce827bd4d86ddf5bc4ff210, visual run 3ae8e15eb4354f9e81e0eb82beb21731: this node required 2 attempts on the unchanged tree; full check ended clean, 1119 unchanged, no drift. One failed first capture and one matching serial recapture; broader rate and root cause unknown. No new lander capture. Different node and symptom from resolved sase-1o4 (deterministic Beads-pane golden drift). Diagnose modal capture readiness without raising timeouts or relaxing pixels.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_stranded.py::test_agents_stranded_resolve_modal_png_snapshot`
- **Repro:** ``

Proposed by sase-1nn.8.4.3.3 note 3. Lander read retained ToolRun 21d0c3596ce827bd4d86ddf5bc4ff210, visual run 3ae8e15eb4354f9e81e0eb82beb21731: this node required 2 attempts on the unchanged tree; full check ended clean, 1119 unchanged, no drift. One failed first capture and one matching serial recapture; broader rate and root cause unknown. No new lander capture. Different node and symptom from resolved sase-1o4 (deterministic Beads-pane golden drift). Diagnose modal capture readiness without raising timeouts or relaxing pixels.

## Notes

[2026-11-17T16:03:36Z · 1dg] Backlog triage: 960646e8ce (2026-11-07) "fix(tui): stabilize the stranded modal and empty Beads PNG captures" root-caused agents_stranded_resolve_modal_120x40 (process-global cache leaks between tests) and added a readiness wait. Only +1 predates it.

## +1 Evidence

> **+1** by `sase-1q2.land` · 2026-10-31 05:09:01 EDT
> **Observed since:** 2026-10-31 04:52:27 EDT
>
> Corroborated by sase-1q2 landing (from PROPOSED FOLLOW-UPs on sase-1q2.4 note 2 and sase-1q2.6 note 1): Full CI 41174188852 (dd72e6d78a) visual-test job 124461878869 FAILED test_agents_stranded_resolve_modal_png_snapshot with 'Timed out waiting for ACE visual render convergence after 30.00s; stable_frames=0/5; frame_digests=[]; pending_workers=[load_task]'. Separately, sase-1q2.4's local 6-worker full screenshot run reported agents_stranded_resolve_modal as unstable-but-passing on recapture while 20/20 serial -n 1 cycles were clean. Both point at modal capture readiness (load_task never settles) under parallel load, not golden drift.

## References

- file:explicit:57fd79de8bb8e8659718a4cd

## Lineage

```mermaid
flowchart TD
    n0["sase-1oa: Stranded resolve-modal PNG intermittently differs before matching recapture [closed]"]
```
