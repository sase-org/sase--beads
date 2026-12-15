# Bead: sase-ol — test\_axe\_constrained\_width\_no\_wrap\_png\_snapshot snapshots the AXE detail pane before its status block renders, so the golden fails under CPU contention

[Bead Pages](../README.md) / sase-ol

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-o9.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-o9.land.md) · **Size:** large
**Created:** 2026-08-17 10:28:53 EDT · **Closed:** 2026-08-24 13:30:15 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-n5][1] | sibling node-specific 'passes in isolation, fails under the full parallel lane' tasks. This one differs in kind: it is a render-convergence race in a PNG snapshot's settle path rather than process-global state leaking between tests, so i... |
| related | [bead:sase-nf][2] | sibling node-specific 'passes in isolation, fails under the full parallel lane' tasks. This one differs in kind: it is a render-convergence race in a PNG snapshot's settle path rather than process-global state leaking between tests, so i... |
| related | [bead:sase-nl][3] | sibling node-specific 'passes in isolation, fails under the full parallel lane' tasks. This one differs in kind: it is a render-convergence race in a PNG snapshot's settle path rather than process-global state leaking between tests, so i... |
| related | [bead:sase-ny][4] | owns 7 ACE PNG goldens that fail deterministically in the SERIAL visual lane (-n 0) and explicitly enumerates its nodes; this node is not among them and passes serially, so it is a distinct convergence defect, but both land in tests/ace/... |
| related | [bead:sase-oe][5] | sibling node-specific 'passes in isolation, fails under the full parallel lane' tasks. This one differs in kind: it is a render-convergence race in a PNG snapshot's settle path rather than process-global state leaking between tests, so i... |
| related | [bead:sase-og][6] | sibling node-specific 'passes in isolation, fails under the full parallel lane' tasks. This one differs in kind: it is a render-convergence race in a PNG snapshot's settle path rather than process-global state leaking between tests, so i... |
| related | [bead:sase-pu][7] | same class (PNG snapshot accepted before async pane content settles under contention) but a different node and wait (AXE status block vs ARTIFACTS/MEMORY resolving…). |
| related | [bead:sase-r5][8] | test_axe_constrained_width_no_wrap_png_snapshot is one of this bead's 36 nodes, but sase-ol diagnoses it as a render-timing defect (the AXE detail pane is snapshotted before its status block renders), not staleness. Do not rebaseline tha... |
| related | [bead:sase-u4][9] | Same node, adjacent defect: sase-ol is the CLOSED pixel-mismatch flake whose fix (72f93fb1f) added the _pin_axe_output_top() wait that this bead reports timing out. Read its close note before touching the settle path. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n5/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nf/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nl/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ny/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oe/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-og/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pu/README.md
[8]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r5/README.md
[9]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-u4/README.md

<!-- sase:links:end -->

## Description

tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py::test_axe_constrained_width_no_wrap_png_snapshot is a reproducible visual convergence flake against golden tests/ace/tui/visual/snapshots/png/axe_constrained_width_no_wrap_60x30.png. Found while landing epic sase-o9; NOT caused by it (proof below).

SYMPTOM: every failure has the identical signature -- changed 23145/586500 pixels (3.946292%), 23144 material at threshold 8. Decoding the failure artifact's actual.svg shows the AXE detail pane missing its whole summary block ('Status: * running', 'Interval: 60s', 'Cycles: 12', 'Errors: 0', 'Chops run: 24'); the pane instead starts at 'CHOPS' and grows a vertical scrollbar. The frame is captured before the dashboard summary fields are populated, so this is an unconverged render, not golden drift or renderer variance.

REPRODUCTION (workspace sase_13):
  just test-visual-contention -- tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py
  -> at the default 26 workers on 2 CPUs, HEAD 26fefdab7: 3 of 4 runs red.
  -> at SASE_VISUAL_CONTENTION_WORKERS=18: HEAD 2 of 2 red; pre-epic base 92934cb04 2 of 3 red.
It also fires in the ordinary lane: the sase-o9 landing gate run (monitor 5fegfcvzqvqs, 2026-08-17) failed exactly this node on gw3, 1 failed / 699 passed / 1 skipped.

PASSES WITHOUT CONTENTION: .venv/bin/python -m pytest -m visual -p no:randomly on the node alone (1 passed) and on the whole file (2 passed); 'just test-visual -- <file>' at 12 workers passed; 'just test-visual -- <node>' passed; three direct '-n 2 --dist=worksteal' runs passed. So an unloaded host hides it, which is why it survives ordinary visual-lane runs.

NOT CAUSED BY EPIC sase-o9: the byte-identical 23145/586500 signature reproduces at 92934cb04, the commit immediately before the epic's first commit cc805197b. sase-o9 touches only proc_observer, procs_pane*, proc_gear_chips, proc_indicator, _member_jump, help_modal/binding_common, docs/ace.md, and the config-center Procs visual helpers -- nothing in the AXE dashboard or its settle path.

LIKELY ROOT CAUSE: the test settles with only 'await page.expect_screen_not_contains("IDLE")' then 'wait_for_visual_idle(page)'. Neither waits on the AXE detail summary block, so under CPU starvation the snapshot wins the race against the status fields. The sibling test in the same file already force-settles the footer by hand before snapshotting, with a comment saying the AXE footer repaint can lag the tab change under xdist -- the same gap, patched narrowly for one widget.

SUGGESTED FIX: wait on a concrete marker of the loaded summary (for example expect the screen to contain 'Chops run:') before ace_png_visual.assert_page_png, or teach wait_for_visual_idle about the AXE detail pane, rather than rebaselining the golden. Do not accept the unconverged frame with --sase-update-visual-snapshots.

VERIFY WITH: just test-visual-contention -- tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py, repeated, expecting green.

## Notes

[2026-08-17T14:29:22Z · sase-o9.land--1] RELATED: sase-ny — owns 7 ACE PNG goldens that fail deterministically in the SERIAL visual lane (-n 0) and explicitly enumerates its nodes; this node is not among them and passes serially, so it is a distinct convergence defect, but both land in tests/ace/tui/visual and a rebaseline done for sase-ny must not sweep this golden in.

[2026-08-17T14:29:36Z · sase-o9.land--1] RELATED: sase-oe, sase-og, sase-n5, sase-nf, sase-nl — sibling node-specific 'passes in isolation, fails under the full parallel lane' tasks. This one differs in kind: it is a render-convergence race in a PNG snapshot's settle path rather than process-global state leaking between tests, so it is out of scope for epic sase-j7's leak-detector work.

[2026-08-17T14:29:53Z · sase-o9.land--1] PROPOSED BY: the sase-o9 land agent while running the epic's check-full gate lineup (monitor 5fegfcvzqvqs). The gate lineup is otherwise green on the landing tree; this node was the only failure and is proven pre-existing at 92934cb04.

[2026-08-25T22:02:56Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ny

[2026-08-25T22:02:57Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-oe

[2026-08-25T22:02:58Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-og

[2026-08-25T22:03:00Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-n5

[2026-08-25T22:03:01Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-nf

[2026-08-25T22:03:02Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-nl

## +1 Evidence

> **+1** by `06j` · 2026-08-18 14:46:25 EDT
> **Observed since:** 2026-08-18 13:59:55 EDT
>
> Independently reproduced while implementing tribe_panel_settled_monitor_gear.md (unrelated tree). tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py::test_axe_constrained_width_no_wrap_png_snapshot failed as part of a just test-visual full run (4 failures total, 3 of which were confirmed unrelated to my diff) while several other concurrent agents (sase-pq.land, sase-pw.5, sase-pw.8, 06l) were running just check/just check-full/just test-visual in the same shared workspace directory sase_22 -- consistent with this bead's CPU-contention diagnosis. Confirms the flake is still present.

> **+1** by `06l--1` · 2026-08-18 14:52:11 EDT
> **Observed since:** 2026-08-18 14:45:22 EDT
>
> Independent reproduction on 2026-08-18 while verifying the unrelated beads_detail_drop_readiness_row tale.
>
> just test-visual with 4 workers (suite-gate bypassed because a long-lived scoped holder left the host pool below the 4-token floor) failed tests/ace/tui/visual/test_ace_png_snapshots_axe_layout.py::test_axe_constrained_width_no_wrap_png_snapshot with the exact signature this bead names: 23145/586500 (3.946292%), 23144 material. Actual PNG is missing Status/Interval/Cycles/Errors/Chops run and shows a vertical scrollbar; golden has the full summary block.
>
> Serial rerun on the same tree (SASE_PYTEST_WORKERS=1 just test-visual -- that node plus five siblings) passed this node in 1.59s. Confirms the CPU-contention settle-path race, not golden drift and not caused by the Beads Readiness-row removal.
>
> Same 4-worker run also failed the sibling node tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_chop_overrun_narrow_png_snapshot with 38412/809216 (4.746817%) and the same missing-summary-block signature; that sibling also passed in the serial rerun. Same root cause (snapshot before the AXE detail status block paints). Did not update either golden.

> **+1** by `sase-qd.land` · 2026-08-18 21:06:52 EDT
> **Observed since:** 2026-08-18 20:34:09 EDT
>
> Reproduced again during epic sase-qd landing: phase bead sase-qd.5's full 'just test-visual' run (2026-08-19, workspace sase_15 tree at 60bc31150) failed this node alone with the same ~3.9% changed-pixel signature while 720 other visual tests passed, and the node passed cleanly in isolation under 'pytest -p no:xdist -m visual'. Confirms the contention-only convergence race is still live on master and still costs one red node per full visual lane run.

## Lineage

```mermaid
flowchart TD
    n0["sase-ol: test_axe_constrained_width_no_wrap_png_snapshot snapshots the AXE detail pane before its status block renders, so the golden fails under CPU contention [closed]"]
```
