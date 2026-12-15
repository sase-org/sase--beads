# Bead: sase-19w — test\_startup\_update\_toast\_png\_snapshot times out on notifications under visual-check load

[Bead Pages](../README.md) / sase-19w

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17d.12.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md) · **Size:** large
**Created:** 2026-09-25 19:47:01 EDT · **Closed:** 2026-10-30 04:43:17 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-144][1] | same startup-toast PNG node; sase-144 is the footer hash mismatch, this task is the 5s notifications timeout under load |
| related | [bead:sase-1mr][2] | Neighbouring update-toast flake (PNG snapshot timeout): different node, same startup toast surface |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-144/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1mr/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_update_toast.py::test_startup_update_toast_png_snapshot`
- **Repro:** `just fix-tui-screenshots --check`

Proposed by sase-17d.12.2 notes #7 and #8 (2026-09-25). Under a 3-worker visual check (load1 about 30-40) the node timed out in wait_for notifications at 5s. The same node passed in isolation in 4.84s on the dirty tree. Fail rate from that report: 1 loaded failure, then a pass in isolation. This is the same node as sase-144, which tracks a footer SVC chip hash mismatch, not this wait timeout. The deck diff does not touch the update-toast fixture. The land agent did not re-run the visual suite.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_update_toast.py::test_startup_update_toast_png_snapshot`
- **Repro:** `just fix-tui-screenshots --check`

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_update_toast.py::test_startup_update_toast_png_snapshot`
- **Repro:** `just fix-tui-screenshots --check`

Proposed by sase-17d.12.2 notes #7 and #8 (2026-09-25). Under a 3-worker visual check (load1 about 30-40) the node timed out in wait_for notifications at 5s. The same node passed in isolation in 4.84s on the dirty tree. Fail rate from that report: 1 loaded failure, then a pass in isolation. This is the same node as sase-144, which tracks a footer SVC chip hash mismatch, not this wait timeout. The deck diff does not touch the update-toast fixture. The land agent did not re-run the visual suite.

## Notes

[2026-10-30T08:43:17Z · sase-1ou.6.land--3] Dormant-flake closeout under the approved sase-1ou dormant_flakes=close decision, 2026-10-30. Not reproducing in the reviewed 30-day evidence window (since 2026-09-30): 802 gate-eligible full-lane records (30 days, at most five failures) plus all 4328 primary ToolRun failure-signature groups; current and historical node aliases/sibling scope searched. Recent scheduled Full CI 40976564464/41011050293, Master Gate 41023260975, and Full CI 40400940314 reviewed. Both scheduled visual manifests and complete capture logs were inspected; no matching failure, and applicable named snapshot records are byte-equal unchanged. Visual nodes are not assumed covered by the ordinary full-run store. Read the full bead, notes and +1 observation dates; no observation in that window and no active epic owns this task. Evidence index file:explicit:890dff19d49df1c066f5a3eb. This is canceled tracking, not a claim of a verified production fix. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-19w: test_startup_update_toast_png_snapshot times out on notifications under visual-check load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
