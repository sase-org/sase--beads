# Bead: sase-1o4 — artifacts Beads stranded PNG snapshot fails identically on master

[Bead Pages](../README.md) / sase-1o4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nn.8.4.land--5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nn.8.4.land.md) · **Size:** large
**Created:** 2026-10-24 15:44:59 EDT · **Closed:** 2026-10-24 22:18:26 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1nn.8.4][1] | Observed as a blocking strict visual failure during the approved 0.18.1 release-gate recheck. |
| related | [bead:sase-1nx][2] | Adjacent TUI visual-golden work, but a different node, image, and repeated-failure pattern. |
| related | [bead:sase-1oa][3] | Same stranded-work feature; separate resolve-modal capture flake from repaired Beads-pane golden drift. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nn/sase-1nn.8.4.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nx/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1oa/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- Node: tests/ace/tui/visual/test_ace_png_snapshots_artifacts_beads_stranded.py::test_artifacts_beads_stranded_png_snapshot
- SHA: 7b1b43755821fb4b6fe9ab8f51d09fcff0e46879

Full CI runs [40108758095](https://github.com/sase-org/sase/actions/runs/40108758095) and [40109539212](https://github.com/sase-org/sase/actions/runs/40109539212) both fail this strict image check on the same SHA. Each reports artifacts_beads_stranded_120x40: updated with exactly 6793/1520532 changed pixels against tests/ace/tui/visual/snapshots/png/artifacts_beads_stranded_120x40.png. The repeated same-SHA mismatch is a confirmed failure, not an intermittent result. Inspect the captured diff and fixture, decide whether rendering or the expected image is wrong, and make an intentional correction after semantic review. Do not relax pixel checks, retry the assertion, or regenerate blindly.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_artifacts_beads_stranded.py::test_artifacts_beads_stranded_png_snapshot`

Full CI runs 40108758095 and 40109539212 fail on the identical SHA with the same expected image and identical 6793/1520532 changed-pixel count.

## Notes

[2026-10-25T02:18:26Z · sase-1nn.8.4.3.land] Resolved by 5e79f6405f: reviewed stranded Beads fixture, semantic assertions, and committed image. Full visual ToolRun 21d0c3596ce827bd4d86ddf5bc4ff210 check/clean, 1119 unchanged, and Full CI 40138926091 attempt 2 visual job 121024210834 succeeds. The five recovered captures are separate nodes and are triaged, not this deterministic golden drift. Evidence file:explicit:57fd79de8bb8e8659718a4cd.

## Lineage

```mermaid
flowchart TD
    n0["sase-1o4: artifacts Beads stranded PNG snapshot fails identically on master [closed]"]
```
