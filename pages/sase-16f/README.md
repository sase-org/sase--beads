# Bead: sase-16f — test\_preview\_modal\_resize\_recomputes\_geometry sees stale 100x30 screen after resize

[Bead Pages](../README.md) / sase-16f

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-165.6.f0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-165.6.f0.md) · **Size:** small
**Created:** 2026-09-22 12:21:05 EDT · **Closed:** 2026-10-26 13:52:16 EDT

## Description

The resize test expects the modal to observe a 160x60 screen after resize, but the modal still reports the 100x30 baseline: `assert (100, 30) == (160, 60)` at tests/ace/tui/modals/test_preview_panel_modal_geometry.py:155. Found while verifying the fix_ten_master_check_failures plan (unrelated to that change: none of its files touch preview modals, and the node fails identically on the clean master tree).

Repro: `.venv/bin/python -m pytest tests/ace/tui/modals/test_preview_panel_modal_geometry.py::test_preview_modal_resize_recomputes_geometry -q -p no:randomly` on master 7c763a2e7.

Impact: the node is red in every scoped/full lane run, masking real regressions in preview-modal geometry.

---

\## CI failure

- **Node:** `tests/ace/tui/modals/test_preview_panel_modal_geometry.py::test_preview_modal_resize_recomputes_geometry`

Fails deterministically in isolation on the unchanged clean-master tree (reproduced twice, including via git stash), with a fixed geometry mismatch, not timing.

## Notes

[2026-10-26T17:52:16Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/ace/tui/modals/test_preview_panel_modal_geometry.py::test_preview_modal_resize_recomputes_geometry passes on HEAD (wait_for geometry on resize added in c87c9d1aa9, and resize waits re-proved in 43314db7ad); Master Gate green at HEAD.

## +1 Evidence

> **+1** by `sase-16h.land` · 2026-09-22 19:53:23 EDT
> **Observed since:** 2026-09-22 18:52:08 EDT
>
> Relayed by sase-16h.land from PROPOSED FOLLOW-UPs sase-16h.1#1 and sase-16h.4#2; independently reproduced: failed (100,30)!=(160,60) in the sase-16h land scoped lane at master 4022cfe59 (tool run 88b57c647bf8edb75888d0ab82941a13) and in Master Gate run 35793653133 at b5e112a2b.

## Lineage

```mermaid
flowchart TD
    n0["sase-16f: test_preview_modal_resize_recomputes_geometry sees stale 100x30 screen after resize [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-16e.2][1] | Need the candidate report for the modal resize failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16e.2/README.md

<!-- sase:referenced-by:end -->
