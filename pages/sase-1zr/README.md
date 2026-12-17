# Bead: sase-1zr — Cleanup-confirmation PNG snapshot never reaches render convergence in Full CI visual-test, passes locally

[Bead Pages](../README.md) / sase-1zr

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zk.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.land/README.md) · **Size:** large
**Created:** 2026-12-16 21:47:10 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_panel_cleanup.py::test_sase_agent_cleanup_confirmation_png_snapshot`
- **Repro:** `Full CI visual-test (just fix-tui-screenshots --check); local: TZ=UTC just fix-tui-screenshots --check -- <node>`

Full CI scheduled run 49950508898 (SHA e56a25d632, 2026-12-17T01:25Z), job `full / visual-test`
(153969202882): 2 failed, 1469 passed. One failure is the known monitor-heading test (sase-1yf),
whose fix 3899e5b3f1 is not in that SHA. The other is new:

    FAILED tests/ace/tui/visual/test_ace_png_snapshots_agents_panel_cleanup.py::test_sase_agent_cleanup_confirmation_png_snapshot
    AssertionError: Timed out waiting for ACE visual render convergence after 30.00s; stable_frames=0/5

The previous Full CI visual-test (run 49878357157 on 36b700c4bb) did not fail this node. Locally on
master 34e1c017f5, `TZ=UTC just fix-tui-screenshots --check -- <node>` passed 2/2 (exact golden
match, 9–10 s each). Seen once in hosted Full CI, 0 times in 2 local runs. The frames never
stabilized, which is a capture-convergence problem rather than golden drift.

## Lineage

```mermaid
flowchart TD
    n0["sase-1zr: Cleanup-confirmation PNG snapshot never reaches render convergence in Full CI visual-test, passes locally [open]"]
```
