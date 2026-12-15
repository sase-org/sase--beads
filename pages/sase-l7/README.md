# Bead: sase-l7 — Audit low-alpha TUI colors for xterm-256 palette remapping

[Bead Pages](../README.md) / sase-l7

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.zx](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.zx.md) · **Size:** medium
**Created:** 2026-08-13 15:37:19 EDT · **Closed:** 2026-08-14 10:46:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-lo][1] | three more node-specific PNG-snapshot stabilization tasks filed within the same few hours on 2026-08-13. Worth checking, when working this bead, whether any of their stale goldens were produced by a wholesale update-mode sweep rather tha... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lo/README.md

<!-- sase:links:end -->

## Description

The prompt-bar snippet-frame fix proved that low-alpha theme colors flattened over dark surfaces can downgrade into xterm-256 slots 16-21, which base16/base24 terminal palettes commonly remap to bright accents. After removing the two unsafe snippet fills, src/sase/ace/tui/styles.tcss still contains 15 percentage-alpha background declarations (including 6-12% warning fills and multiple 22-40% accent fills). Audit every remaining declaration in its actual compositing context, add a reusable palette-safety regression guard where appropriate, replace unsafe state encoding with opaque hue/weight treatments, and update only causally affected visual goldens. Keep terminal capability detection and forcing truecolor out of scope.

## Notes

[2026-08-14T14:46:36Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). These are per-node visual-snapshot stabilizations (artifacts/beads provider inventory, frontmatter panel, preview panel reference, the low-alpha xterm-256 palette audit) plus the just test-visual-update blast-radius defect. The PNG suite is excluded from 'just test' and 'just test-cov', so none of these blocks the shared check/check-full gates, and today's 'tools/selection_health --fail-on-new-flake' run names 12 reproducible flakes, none of them a PNG node. The update-mode hazard in sase-lo is real but mitigated by review discipline (goldens land in a diff). Re-file with a +1 if a golden mismatch blocks a landing.

## Lineage

```mermaid
flowchart TD
    n0["sase-l7: Audit low-alpha TUI colors for xterm-256 palette remapping [closed]"]
```
