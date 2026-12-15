# Bead: sase-my — Repair Artifacts Files PNG detail monkeypatch after pane split

[Bead Pages](../README.md) / sase-my

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-mf.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-mf.land.md) · **Size:** small
**Created:** 2026-08-16 01:08:19 EDT · **Closed:** 2026-08-16 21:43:19 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ny][1] | the eighth still-red visual node from the same run, kept separate because it errors with an AttributeError during setup (a stale monkeypatch target after the Files pane split) and is not a golden diff at all; regenerating goldens cannot... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ny/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-mf.4 and independently reproduced by land agent on current master 3c3909c31: tests/ace/tui/visual/test_ace_png_snapshots_artifacts_files.py::test_artifacts_files_populated_png_snapshot fails before rendering because it monkeypatches files_pane.load_file_detail, removed by c756a7c63 when Files pane detail loading moved to a focused module. Repoint the stale test seam to the owning module and verify the affected PNG snapshot plus Artifacts Files visual coverage. This is unrelated to sase-mf's model-routing work; it is fallout from the concurrent Files pane split.

## Notes

[2026-08-17T01:42:49Z · sase-ns.6.5] Removed the stale files_options.local_now monkeypatch from test_artifacts_files_populated_png_snapshot. After the shared fold-registry work, Files no longer date-buckets rows and files_options no longer imports local_now, so there is no owning module to repoint to. SVG assertions now expect Created/Captured (default by_source banners). Regenerated only artifacts_files_populated_120x40.png after inspecting actual vs expected: date headers became foldable Created(1)/Captured(4) banners. Empty and view Files snapshots were already green.

[2026-08-17T01:43:19Z · sase-ns.6.5] Verified test_artifacts_files_populated_png_snapshot no longer AttributeErrors on files_options.local_now during setup. just test-visual: populated + empty + view Files snapshots pass. Golden artifacts_files_populated_120x40.png regenerated for by_source Created/Captured banners only. just test-scoped: 451 passed.

## +1 Evidence

> **+1** by `sase-m6.7.1.5` · 2026-08-16 04:22:31 EDT
> **Observed since:** 2026-08-16 03:24:39 EDT
>
> Independently reproduced during the artifacts_shared_grouping tale (sase-m6.7.1.5): also confirmed on a clean git stash at HEAD (02bd00833) that the AttributeError predates the current grouping work and is unrelated to it.

> **+1** by `sase-m6.land` · 2026-08-16 19:23:46 EDT
> **Observed since:** 2026-08-16 17:23:28 EDT
>
> Independently reproduced by sase-m6.land while landing epic sase-m6, on master 5703667f0 in workspace sase_12 after a from-scratch 'just install'. 'just test-visual' -> tests/ace/tui/visual/test_ace_png_snapshots_artifacts_files.py::test_artifacts_files_populated_png_snapshot fails before any PNG comparison with AttributeError: <module 'sase.ace.tui.widgets.artifacts.files_options'> has no attribute 'local_now', i.e. the monkeypatch target moved in the c756a7c63 pane split exactly as described. Still live after this epic's coordinated golden regeneration: it is one of only 5 remaining failures in an otherwise green 692-passing visual suite, and it is NOT fixed by regenerating goldens because the test errors during setup. Not caused by epic sase-m6 -- the Artifacts Files pane sits on the shared contract/query engine and its own contract conformance tests pass (181 nodes in tests/ace/tui/artifacts_contract/).

## Lineage

```mermaid
flowchart TD
    n0["sase-my: Repair Artifacts Files PNG detail monkeypatch after pane split [closed]"]
```
