# Bead: sase-uy — test\_commits\_sidecar\_filter\_png\_snapshot can capture before the Artifacts pane brief settles

[Bead Pages](../README.md) / sase-uy

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-um.5.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-um.5.1.land.md) · **Size:** small
**Created:** 2026-08-28 03:28:00 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-r5][1] | The closed visual-backlog task documents why readiness races must be fixed semantically instead of rebaselined; sase-uy is the node-specific missing pane-brief wait discovered during that class of regeneration. |
| related | [bead:sase-vo][2] | Sibling node in the same file with the same remedy shape: add an explicit semantic wait before assert_page_png because wait_for_visual_idle is not a sufficient readiness signal for this pane. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r5/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vo/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY phase bead sase-um.5.1.2 note #1. During that phases bulk just update-visual-snapshots run, tests/ace/tui/visual/test_ace_png_snapshots_commits.py::test_commits_sidecar_filter_png_snapshot captured the raced pre-brief frame. Every subsequent isolated and full visual run then failed because the async ArtifactsPaneBrief reliably finished before the real assertion. A scoped recapture restored the intended frame and passed four repeated runs. Current source waits for sidecar filter state, commit text, and generic visual idle, but unlike neighboring Stitches snapshots it never waits for the pane-brief text Commits landed through SASE. Add an explicit semantic wait before assert_page_png so bulk regeneration cannot bless the pre-brief frame again.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_commits.py::test_commits_sidecar_filter_png_snapshot`
- **Repro:** `just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_commits.py::test_commits_sidecar_filter_png_snapshot --sase-update-visual-snapshots`

Bulk regeneration captured the pre-brief frame once; the resulting golden then failed every isolated and full run because the async hint normally settled first. Scoped recapture passed four repeated runs. The race is in snapshot readiness, not product rendering, and current source has no semantic wait for the Stitches pane brief.

## Lineage

```mermaid
flowchart TD
    n0["sase-uy: test_commits_sidecar_filter_png_snapshot can capture before the Artifacts pane brief settles [closed]"]
```
