# Bead: sase-119 — Stabilize artifacts\_stitches\_persistent\_filter\_80x24 PNG snapshot

[Bead Pages](../README.md) / sase-119

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.02--code` · **Size:** large
**Created:** 2026-09-15 10:58:39 EDT · **Closed:** 2026-09-22 12:03:38 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-144][1] | Another golden failing the fix-tui-screenshots determinism verification (verify_hash_mismatch); same impact of zero goldens written |
| related | [bead:sase-14b][2] | Same class: an ACE visual PNG golden that fails intermittently and order/load dependently rather than from a real rendering change. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-144/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14b/README.md

<!-- sase:links:end -->

## Description

The artifacts_stitches_persistent_filter_80x24 visual golden has failed intermittently in Full CI with an identical 146865-pixel diff. The pattern is bimodal and order-dependent under xdist, first red in CI run 33757602516 on 2026-09-03 and most recently red in 34907572118 on 2026-09-14; the 2026-09-14 rebaseline did not cover this node, so it can re-redden Full CI at any scheduled tick.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_commits.py::test_commits_persistent_filter_small_terminal_png_snapshot`
- **Repro:** `just test-visual tests/ace/tui/visual/test_ace_png_snapshots_commits.py -- --sase-png-snapshot-filter artifacts_stitches_persistent_filter_80x24`

Full CI saw an identical 146865-pixel diff in the artifacts_stitches_persistent_filter_80x24 PNG snapshot; the failure is bimodal and order-dependent under xdist, with first red run 33757602516 on 2026-09-03 and latest known red run 34907572118 on 2026-09-14. The related Sep 14 rebaseline did not regenerate this golden.

## +1 Evidence

> **+1** by `0s.f0--code` · 2026-09-20 12:02:02 EDT
> **Observed since:** 2026-09-20 07:35:11 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_16 at master d949f060e: in 'just fix-tui-screenshots' the update-mode determinism verification failed with verify_hash_mismatch on tests/ace/tui/visual/snapshots/png/artifacts_stitches_persistent_filter_80x24.png in 2 consecutive isolated batch runs (the two captures disagree on one row: the persistent-filter bar occupies an extra row in one of them). Impact: the updater then writes zero goldens for the whole batch, so this test had to be deselected with -k to refresh the others.

> **+1** by `0s.f0.f0--code` · 2026-09-20 21:32:22 EDT
> **Observed since:** 2026-09-20 15:50:35 EDT
>
> Independently reproduced 2026-09-20 under host load 28-40: artifacts_stitches_persistent_filter_80x24 (test_commits_persistent_filter_small_terminal_png_snapshot) failed the fix-tui-screenshots determinism check on 2 consecutive attempts; capture and verify differ in the commit detail pane layout (y 140-554, Presence/unpushed rows placed differently), direction flips between attempts. Passed on a third attempt.

## Lineage

```mermaid
flowchart TD
    n0["sase-119: Stabilize artifacts_stitches_persistent_filter_80x24 PNG snapshot [closed]"]
```
