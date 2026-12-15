# Bead: sase-u4 — test\_axe\_constrained\_width\_no\_wrap\_png\_snapshot times out on the 15s \_pin\_axe\_output\_top wait under the parallel visual lane, passes in isolation

[Bead Pages](../README.md) / sase-u4

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-tj.10.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-tj.10.land.md) · **Size:** large
**Created:** 2026-08-26 07:25:42 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ol][1] | Same node, adjacent defect: sase-ol is the CLOSED pixel-mismatch flake whose fix (72f93fb1f) added the _pin_axe_output_top() wait that this bead reports timing out. Read its close note before touching the settle path. |
| related | [bead:sase-r5][2] | This node is one of sase-r5's 36 listed goldens, but nothing here is golden staleness -- the node raises inside a 15s wait before any PNG is captured. Do not rebaseline it under that bead. |
| related | [bead:sase-up][3] | adjacent visual-lane report surfaced while triaging the 360-golden mismatch; not the same defect |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ol/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r5/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-up/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py::test_axe_constrained_width_no_wrap_png_snapshot`
- **Repro:** `just test-visual -q`

PROPOSED BY: closed phase bead sase-tj.10.3 (note #2, 2026-08-25T23:02:04Z) of epic
sase-tj.10; routed here by that epic's land agent. Not caused by sase-tj.10, which
touched no AXE code: its diff is the Artifacts Agent pane, the fast-startup sub-tab
inventory, and the artifacts_* PNG goldens.

FAILURE MODE (this is NOT a pixel mismatch): the node times out inside
_pin_axe_output_top (tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py:47) on
wait_for_state(..., description="AXE output scroll pinned to top", timeout=15.0),
raising before any PNG is captured. Recorded call duration in the red run was 16.23s
against a 15s budget.

FAIL/PASS OBSERVATIONS on master e8de34fe0 (clean tree, workspace sase_15,
2026-08-26):
  - `just test-visual -q` run 1: RED. 7 failed, 803 passed, 1 skipped in 204.49s.
    This node failed with the timeout above (the other 6 failures were the
    sase-tj.10.3 Agent-pane goldens, a separate deterministic defect fixed in that
    epic's landing).
  - `just test-visual -q -- tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py`
    (2 nodes, no lane contention): GREEN, call duration 2.22s -- 7x under the wait
    budget.
  - `just test-visual -q` run 2 (same tree, after the Agent-pane fix): GREEN.
    810 passed, 1 skipped in 192.34s. So the node passed and failed on an unchanged
    tree.
  Fail rate: 1 of 2 full parallel visual lanes; 0 of 2 isolated runs.

SERIAL VS PARALLEL: only reproduced under `just test-visual`'s parallel xdist lane.
Never reproduced when the file is run alone. The 7x call-duration spread between the
two conditions is the signal: the 15s ceiling is sized for an unloaded host, and the
scroll-pin predicate does not converge within it when the lane is saturated.

RELATED, NOT DUPLICATE: sase-ol owns the same node but a different defect -- an
unconverged AXE summary block producing a deterministic 23145/586500-pixel mismatch.
It is CLOSED, fixed by 72f93fb1f, and that fix is what introduced
_pin_axe_output_top(). This report is about that new wait timing out, not about the
summary block, and the failure never reaches pixel comparison. sase-r5 lists this node
in its 36-golden rebaseline backlog; do not rebaseline it -- there is no golden drift
here.

## +1 Evidence

> **+1** by `sase-um.5.1.land` · 2026-08-28 03:26:52 EDT
> **Observed since:** 2026-08-28 03:18:18 EDT
>
> PROPOSED BY sase-um.5.1.3 note #5. The phase plan independently observed tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py::test_axe_constrained_width_no_wrap_png_snapshot fail once under the visual lane, then pass locally; the epic deliberately left the golden unchanged because the failure is the known pre-snapshot convergence timeout owned by sase-u4.

## Lineage

```mermaid
flowchart TD
    n0["sase-u4: test_axe_constrained_width_no_wrap_png_snapshot times out on the 15s _pin_axe_output_top wait under the parallel visual lane, passes in isolation [closed]"]
```
