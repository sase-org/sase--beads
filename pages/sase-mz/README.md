# Bead: sase-mz — Repair Artifacts Files PNG detail monkeypatch after pane split

[Bead Pages](../README.md) / sase-mz

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-mf.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-mf.land.md) · **Size:** small
**Created:** 2026-08-16 01:08:42 EDT · **Closed:** 2026-08-16 01:49:10 EDT

## Description

Proposed by phase sase-mf.4 and independently reproduced by land agent on current master 3c3909c31: tests/ace/tui/visual/test_ace_png_snapshots_artifacts_files.py::test_artifacts_files_populated_png_snapshot fails before rendering because it monkeypatches files_pane.load_file_detail, removed by c756a7c63 when Files pane detail loading moved to a focused module. Repoint the stale test seam to the owning module and verify the affected PNG snapshot plus Artifacts Files visual coverage. This is unrelated to sase-mf's model-routing work; it is fallout from the concurrent Files pane split.

## Notes

[2026-08-16T05:49:10Z · sase-mf.land] Duplicate: sase-mf.land created sase-my and sase-mz 23 seconds apart from the same phase sase-mf.4 proposal, with identical titles and descriptions (stale files_pane.load_file_detail monkeypatch in test_ace_png_snapshots_artifacts_files.py after c756a7c63). Keeping sase-my (ready) as the single tracker; verified on master 3a783a411 that test_artifacts_files_populated_png_snapshot still fails with AttributeError, so the work is real and remains open under sase-my.

## Lineage

```mermaid
flowchart TD
    n0["sase-mz: Repair Artifacts Files PNG detail monkeypatch after pane split [closed]"]
```
