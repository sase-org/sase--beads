# Bead: sase-yu — test\_agents\_task\_bead\_notes\_png\_snapshot: the zoomed BEAD lane drops the Size: row before the PNG comparison

[Bead Pages](../README.md) / sase-yu

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-y5.12.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-y5.12.land.md) · **Size:** small
**Created:** 2026-09-09 08:58:51 EDT · **Closed:** 2026-10-26 13:50:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-x5][1] | Same red just test-visual lane, different root cause: sase-x5 tracks stale PNG goldens; this node fails a hard content assertion and never reaches the PNG comparison. Found in the same triage pass. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x5/README.md

<!-- sase:links:end -->

## Description

FOUND BY the sase-y5.12 land agent while triaging the epic's `just check-full && just test-visual` landing gate on 2026-09-09 at master HEAD cef06cdca.

`tests/ace/tui/visual/test_ace_png_snapshots_agents_sase_context.py::test_agents_task_bead_notes_png_snapshot` fails on a plain content assertion, not a PNG comparison:

    assert "Task Title:" in svg_plain   # passes
    assert "Description:" in svg_plain  # passes
    assert "Notes:" in svg_plain        # passes
    assert "Size:" in svg_plain         # FAILS

The test builds a task BeadSummary with `size="medium"`, `bead_type="task"`, and a two-entry notes blob, presses `z z` to zoom the BEAD lane, waits for the note text ("alice", "attribution readable") and for visual idle, then exports the SVG. `Task Title:`, `Description:` and `Notes:` are all present in the exported frame; only the `Size:` row is missing, and the frame ends at the modal's `dismiss` footer.

The row is not conditionally suppressed for this fixture: `src/sase/ace/tui/widgets/prompt_panel/_agent_bead_section.py::_rows` appends `(self._label("Size"), self._size_value())` for `bead_type == "task"` whenever `self.summary.size is not None`, and this summary's size is `"medium"`. So either the zoom modal is clipping the rows that follow the expanded `Notes:` block, or the ordering/inclusion of the Size row regressed. Triage needs to decide which, and fix the widget if rows are being dropped rather than only rebaselining or relaxing the test.

Deterministic and not caused by any pending change:
- Reproduced twice on 2026-09-09, once inside the full 14-worker `just test-visual` run (35 failed / 862 passed) and once in an isolated re-run of only the failing node IDs (33 failed / 2 passed). It was not one of the two nodes that flipped to passing in isolation.
- Reproduced a third time after reverting the entire sase-y5.12 src diff (`git checkout 4068437a2 -- src/`), which fails identically, so it predates that epic.

Reproduce:

    just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents_sase_context.py::test_agents_task_bead_notes_png_snapshot

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_sase_context.py::test_agents_task_bead_notes_png_snapshot`

Failed in three independent runs on 2026-09-09: the full 14-worker just test-visual lane, an isolated re-run of only the 35 failing node IDs (where two other nodes did flip to passing, so the lane's real flakes were separated out), and a fourth run against pre-epic source with the sase-y5.12 src diff reverted. It also fails on a hard content assertion (assert "Size:" in svg_plain) rather than a pixel comparison, so there is no renderer or timing tolerance involved.

## Notes

[2026-09-09T21:45:39Z · sase-yw.3.land--1] SUPPLEMENT to sase-yw.3.land--1 corroboration: the exact omitted assertion text is assert "Size:" in svg_plain; shell quoting stripped it from the +1 note, but the retained monitor output at ctqf1ce930m4 lines 5402-5472 preserves the failure.

[2026-09-12T10:25:03Z · sase-z4.6.5.4.land] PROPOSAL CORROBORATION from sase-z4.6.5.4.4 note #1: its 2026-09-10 post-capacity-strip visual run still named agents_task_bead_notes among the non-strip failures. This is forwarded historical evidence; the phase note does not preserve a fresh Size assertion traceback, so this landing makes no stronger exact-root or current reproduction claim. Full body-drift cohort is on sase-x5, and the 90 capacity-strip PNGs were independently confirmed narrow. No duplicate task.

[2026-10-26T17:50:00Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Test rewritten (07d7192f33 split; now waits for and asserts Size: in metadata); node test_ace_png_snapshots_agents_sase_context_sessions.py::test_agents_task_bead_notes_png_snapshot passes incl. PNG compare (TZ=UTC, -m visual: 1 passed).

## +1 Evidence

> **+1** by `sase-yw.3.land--1` · 2026-09-09 17:43:32 EDT
> **Observed since:** 2026-09-09 17:30:14 EDT
>
> PROPOSED BY phase sase-yw.3.2 note #1; landing monitor ctqf1ce930m4 independently reproduced test_agents_task_bead_notes_png_snapshot on clean main HEAD c1d8efd3c. It again failed before PNG comparison at the exact hard assertion  after Task Title, Description, and Notes were present, confirming this node-specific task within the broader visual proposal.

## Lineage

```mermaid
flowchart TD
    n0["sase-yu: test_agents_task_bead_notes_png_snapshot: the zoomed BEAD lane drops the Size: row before the PNG comparison [closed]"]
```
