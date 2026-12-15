# Bead: sase-os — artifacts\_split PNG goldens snapshot the no-selection empty-details frame, so the split widths cover no selected detail

[Bead Pages](../README.md) / sase-os

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ns.6.6.6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ns.6.6.6.land/README.md) · **Size:** small
**Created:** 2026-08-17 13:53:30 EDT · **Closed:** 2026-08-24 13:26:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-lo][1] | 'just test-visual-update rewrites every PNG golden in the suite, silently absorbing unrelated drift'. Directly constrains the fix mechanism: update only the named nodes, never the whole suite. |
| related | [bead:sase-ny][2] | the rebaseline task this was discovered under (worked as epic phase sase-ns.6.6.6.2, commit 24481abd4). It accepted these four goldens as correct-for-current-behavior; this task revisits what behavior they should capture, so read its clo... |
| related | [bead:sase-r5][3] | the four test_artifacts_split_mode_png_snapshot rows are in this bead's list, but sase-os diagnoses them as fixture defects (the goldens snapshot the no-selection empty-details frame, so the split widths cover no selected detail). Regene... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lo/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ny/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r5/README.md

<!-- sase:links:end -->

## Description

DISCOVERED BY: epic sase-ns.6.6.6 phase sase-ns.6.6.6.2, recorded as a PROPOSED FOLLOW-UP while rebaselining the eleven stale ACE PNG goldens (commit 24481abd4).

OBSERVATION: the four tests/ace/tui/visual/test_ace_png_snapshots_artifacts_split.py nodes --

  test_artifacts_split_mode_png_snapshot[narrow-size0-artifacts_split_narrow_120x40]
  test_artifacts_split_mode_png_snapshot[even-size1-artifacts_split_even_120x40]
  test_artifacts_split_mode_png_snapshot[wide-size2-artifacts_split_wide_120x40]
  test_artifacts_split_mode_png_snapshot[narrow-size3-artifacts_split_narrow_80x24]

-- never call select_entry_target, unlike the dedicated beads snapshot. Their goldens therefore capture the empty-details frame that renders when nothing is selected. That was not obvious until the rebaseline surfaced it: the accepted 2026-08-17 goldens are correct for what the tests currently do, so this is missing coverage rather than a stale golden, and the visual lane is green today.

IMPACT: the split-width goldens are the only pixel-level contract for how the details pane divides at narrow / even / wide, and right now none of them exercises a populated details pane. A regression in how selected-entry detail reflows at any split width would not be caught by this suite.

SCOPE: decide whether selected-detail coverage is wanted at each split width. If it is, teach the four split tests to select alpha-ready after load (mirroring the dedicated beads snapshot) and rebaseline ONLY those four goldens with --sase-update-visual-snapshots on the specific node IDs. Adding four new selected-state nodes alongside the existing empty-state ones is also acceptable and keeps both frames covered; prefer that if the empty-details frame is itself worth pinning.

HARD CONSTRAINT: never run just test-visual-update broadly. Closed bead sase-lo records that it rewrites every golden in the suite and silently absorbs unrelated drift.

VERIFICATION: a serial (-n 0 -m visual) run over tests/ace/tui/visual/ is green, and git status shows no golden modified outside the four (or the newly added ones). just install && just check green.

## Notes

[2026-08-17T17:53:49Z · sase-ns.6.6.6.land] RELATED: sase-ny — the rebaseline task this was discovered under (worked as epic phase sase-ns.6.6.6.2, commit 24481abd4). It accepted these four goldens as correct-for-current-behavior; this task revisits what behavior they should capture, so read its close note first.

[2026-08-17T17:54:04Z · sase-ns.6.6.6.land] RELATED: sase-lo — 'just test-visual-update rewrites every PNG golden in the suite, silently absorbing unrelated drift'. Directly constrains the fix mechanism: update only the named nodes, never the whole suite.

[2026-08-20T02:10:38Z · sase-qy.land] RELATED: sase-qy land — skipped regenerating the four artifacts_split PNG goldens because this bead owns the empty-details fixture. The persistent Bead/File query bar from sase-qy.2 now also shifts those frames (plus r6 limit:N / Ctrl+J/K footer). When this bead teaches the split tests to select a row, rebaseline those four nodes (and only those) so they pick up the always-on bar.

[2026-08-25T22:03:09Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ny

[2026-08-25T22:03:10Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-lo

## Lineage

```mermaid
flowchart TD
    n0["sase-os: artifacts_split PNG goldens snapshot the no-selection empty-details frame, so the split widths cover no selected detail [closed]"]
```
