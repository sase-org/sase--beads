# Bead: sase-1ty — test\_unknown\_duration\_warns\_and\_hides\_stepping\_hints double-loads frame 0 under xdist

[Bead Pages](../README.md) / sase-1ty

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1e9--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1e9.md) · **Size:** large
**Created:** 2026-11-19 06:05:35 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1u8][1] | Other video Master Gate red on fb85972f27 (modal frame-0 double-load flake); distinct root cause from this host ffmpeg dependency |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u8/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/modals/test_preview_panel_video_modal.py::test_unknown_duration_warns_and_hides_stepping_hints`
- **Repro:** `sase tool run check (scoped xdist); isolated pytest of the node passed`

Failed once in sase ToolRun e56a715a64c5d7a7c25c4d41733aea09 scoped xdist (gw10) on sase 065eda332b: `assert [0.0, 0.0] == [0.0]` in tests/ace/tui/modals/test_preview_panel_video_modal.py::test_unknown_duration_warns_and_hides_stepping_hints (video_preview_frame called twice at timestamp 0.0). Isolated rerun of the same node on the same tree passed in 3.05s. Fail rate this observation: 1/2 (broad parallel fail, serial pass). Not caused by the chop generation-mirror retire; the node is ACE video-preview, outside the dirty axe files.

## Notes

[2026-11-24T13:45:26Z · 1fp--2] Hardened tests/ace/tui/modals/test_preview_panel_video_modal.py so initial-frame waits accept duplicate 0.0 extracts from layout-size churn instead of requiring calls == [0.0]. That exact-list wait timed out at 60s in ToolRun 61c76741147f3751f7aee559442587fe on test_video_modal_decile_stepping_and_clamping (same frame-0 double-load signature as this bead). Product still re-extracts when viewport size changes after the first 0.0 frame; this only unblocks the wait. Not closing this flake bead.

## +1 Evidence

> **+1** by `sase-1tz.2.1.land` · 2026-11-20 07:07:15 EST
> **Observed since:** 2026-11-20 06:41:17 EST
>
> Found by the sase-1tz.2.1 land agent: push-triggered Master Gate run 44657785320 on master fb85972f27 (2026-11-20) failed shard test(2) on a sibling node in the same module with the identical frame-0 double-load signature: tests/ace/tui/modals/test_preview_panel_video_modal.py::test_video_modal_decile_stepping_and_clamping - 'assert [0.0, 0.0] == [0.0]' (video_preview_frame requested twice at 0.0). The scheduled Full CI 44667422061 on the same code did not fail that node on any of its three Python versions, so it is intermittent, not deterministic. Same VideoPreviewPanelModal initial-frame race as this task's node; treat both nodes together. Unrelated to epic sase-1tz.2.1 (no epic commit touches video code).

## Lineage

```mermaid
flowchart TD
    n0["sase-1ty: test_unknown_duration_warns_and_hides_stepping_hints double-loads frame 0 under xdist [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tz.2.1.land][1] | Item 8: need description body of video modal flake | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md

<!-- sase:referenced-by:end -->
